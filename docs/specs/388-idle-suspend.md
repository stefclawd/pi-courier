# `idleSuspendMinutes`(空闲自动挂起)spec #388 PR2

来源 issue:#388(PR1 手动挂起已合并;本文覆盖 maintainer 拆出的 PR2:`idleSuspendMinutes` 自动挂起)。PR1 的 busy 检测、串行门、outcome 门、ownership guard(#392 三轮评审定形)是本文复用的地基,不再重复规定。

## Problem Statement

多工程模式下,每个收过消息的项目房都永久占着一个空闲 pi 子进程(实测每房约 220 MB RSS)。PR1 给了操作员手动动词 `/pmctl suspend`,但 10 个房间的宿主机上没人会天天记得敲它 —— 该停的还是会一直闲着。缺的是配置化的自动挂起:某房 N 分钟没有入站消息就自动走 PR1 的挂起路径(先公告、忙时跳过、下一条消息自动续上)。

## Solution

新增全局配置 `idleSuspendMinutes: <n>` + 项目级覆盖 `projects.<roomId>.idleSuspendMinutes`:

1. **空闲定义 = 入站消息时间戳**。`ProjectManager.markRoomActivity(roomId)` 记录 `lastInboundAt`(in-memory,不落盘 —— 桥重启后没有任何项目进程,计时器随配置重新起算即可)。桥在消息分发入口(含命令、反应 —— 操作员直觉是"这房用过",不只有发给 agent 的 prompt)对项目房调用一次。缺省 = 从进程懒启动时刻起算。
2. **计时器**:独立 `IdleSuspendTimer`(`src/rpc/idle-suspend.ts`),由 `ProjectManager` 持有。复用 `reminder-clock`/`schedule-clock` 已付学费的三条:单 timer、tick 单飞(re-entry 只警告并重排)、`setTimeout` 2^31-1 上限。粒度是"分钟",所以用固定 60s 粗粒度 tick 而非按最早到期时间排针 —— 对分钟级截止足够,且代码更少。tick 逐房比较 `now - lastInboundAt ≥ deadline`,到期房调用 PR1 的 `suspendProjectIfIdle`(绝不另写第二条停止路径)。
3. **配置语义**:`idleSuspendMinutes` 缺省/0 = 该房禁用;项目级覆盖全局(含 0 关闭)。`/pmctl mv`/配置热更后 tick 逐次现读配置,不缓存。`sanitizeFileConfig` 现状已放行未知键,PR2 只需在 `ProjectConfig` 增加类型与校验(正整数,非法值 → warn + 按禁用处理)。
4. **公告先于停止**:决定挂起后、调用 `suspendProjectIfIdle` 前,经 `notifyRoom` 向该房发 i18n 公告("⏸️ 已 N 分钟无活动 —— 自动挂起本项目 agent。发条消息即可继续,会话原样接续。")。busy 结果**不公告**(房间在用,不算空闲,别打扰);`suspended` 结果下一条日志行记 `[auto-idle]`。`/pmctl list` 对自动挂起的房显示 `⏸️ suspended (auto, idle <n>min)` 与手动挂起同标记、可区分。
5. **忙时跳过、幂等重试**:outcome 为 `busy`(含状态不可读的安全侧)→ 本 tick 跳过,不动 `lastInboundAt`,下个 tick 自然重查;`suspended` → 正常挂起;已被手动挂起/无进程的房 → 跳过(幂等)。**`isRoomBusy` 增加超时**(PR #392 评审 follow-up:楔死的子进程不得楔死 tick):`getState()` 包 10s 超时,超时按 busy 处理 —— 手动路径回执"忙",计时器路径跳过本轮,永不错杀。
6. **门快照竞态收口**(PR #392 评审留给 PR2 的设计题):`getRpcForRoom` 在入口 await 一次门,但 await 与 spawn 注册之间仍有窗口 —— 计时器恰在此窗口存门、停进程,消息再 spawn 即绕过挂起(PR1 唯一未关的缝)。收口方案:**spawn 注册前重查门** —— `spawnProjectRpc` 在 `projectRpcs.set` 前再读一次 `suspending`;有门则 await 后重新读绑定再来(有界循环,门释开后绑定可能已被 rm/mv 改写,复用 PR1 的 post-gate 现读)。配套不变式:`decideAndSuspend` 的挂起标记写入增加 `!isRunning(roomId)` 条件 —— 有进程在跑就是挂起的终点(与 `spawnProjectRpc` 清标记同一条不变式,双向自愈)。
7. **与桥重启的代际窗收口**(PR #392 评审 follow-up):`stopAll` 在**完成时再 bump 一次** `suspendGeneration` —— 在停止循环中途起门、决策晚于 wipe 落地的挂起,代际比较必失败,标记绝不复活("重启后一切未启动"不变式)。计时器本身在 `stopAll` 入口先停 tick(wipe 期间不再做新决策)。
8. **测试缝**:timer 构造注入 `now()`、`notifyRoom`、tick 间隔回调;沿用 PR1 的"悬停 stop"测试手法(hang-the-stop)构造竞态。

## User Stories

1. As 宿主机操作员, I want `idleSuspendMinutes` 全局/项目级配置, so that 不配置就不受影响,想省资源的房几分钟没活动就自动释放。
2. As 房间用户, I want 挂起前收到公告、发条消息就能原样续上, so that 不会被静默断线,也知道为什么刚才变慢了一拍(重拉进程)。
3. As 操作员, I want 忙的房永不自动挂起、楔死的状态读按忙处理, so that 正在生成的回答和排队消息绝不误杀、tick 也永不卡死。
4. As 操作员, I want 消息永远不绕过在途挂起、标记与进程状态互相自愈, so that `/pmctl list` 的口径始终真实。
5. As 操作员, I want 桥重启后计时器随配置干净重起, so that 不残留任何跨重启的挂起/计时状态。

## Acceptance

- 单测(`tests/idle-suspend.test.ts` + `tests/project-manager.test.ts` 扩展):
  - 配置:缺省/0/非法值 → 不起 timer;项目级覆盖全局;热更后 tick 现读生效;
  - 空闲判定:无 `lastInboundAt`(仅懒启动)到期也挂起;入站消息(含命令)重置时钟;非项目房不受管;
  - 公告:决定挂起 → `notifyRoom` 在 `suspendProjectIfIdle` 之前收到公告;busy → 不公告不停止;
  - 忙时跳过:isStreaming/pending>0/不可读 → 跳过且 `lastInboundAt` 不动;`getState` 悬挂 10s → 按 busy;
  - 门快照竞态:消息在门存入窗口内到达 → 重查门后等待,绝不双进程;标记与 `isRunning` 互斥(挂起决策落地时有新实例 → 不标记);
  - stopAll 代际:tick 中途起门的挂起在 wipe 后不复活;`stopAll` 先停 tick;
  - 幂等:手动已挂起/无进程的房到期为 no-op;`/pmctl list` 显示 `(auto, idle N min)`。
- 用户可见文案双表同步(`src/i18n/zh.ts` 键集基准,`en.ts` 镜像)。

## 非目标

- 持久化挂起状态/空闲时钟(重启坍缩为"未启动"是特性不是缺陷);
- CPU/内存阈值式挂起(只按消息空闲);
- 挂起前等待未完成 bash 命令的策略变更(busy 语义已覆盖)。
