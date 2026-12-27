# Harbor — LMili 适配版

- 原仓：https://github.com/nkomarn/Harbor （克隆时版本 `1.6.4-SNAPSHOT`，
  本适配版定为 `1.6.4-lmili.1`；manifest 写的 gradle 不对，上游是 Maven）
- 协议：MIT，保留原仓 `LICENSE` 与署名
- LMili 插件 id：`lmili.harbor`

## 改动

- 新增 `src/main/resources/lmili.json`（进 jar 根）：id `lmili.harbor`，
  通用插件声明 `mainClass: xyz.nkomarn.harbor.Harbor`，trust `LOCAL`。
- `plugin.yml`：新增 `folia-supported: true` 与 `mili-supported: true`，
  版本同步为 `1.6.4-lmili.1`。
- 调度适配层：新增 `xyz.nkomarn.harbor.lmili.scheduler` 包（自
  LMili-Plugin-Template universal 抽象、经 GSit 适配版复制改包名），
  检测顺序 LMili → Folia → Paper → Bukkit；LMili 上全部走统一调度
  `Mili.scheduler()`，不自建线程。
- 全部 Bukkit 调度调用改走适配层：
  - `Checker`：不再继承 `BukkitRunnable`，异步重复检查走
    `runAsyncRepeating`；instant-skip 的 `runTask`、resetStatus 的
    `runTaskLater` 改 `runGlobal` / `runDelayed`；`ensureMain` 在
    LMili/Folia 上不再判 `isPrimaryThread`，统一走 `runGlobal`。
  - `AccelerateNightTask`：`runTaskTimer(1,1)` 改 `runRepeating`，
    自取消改持 `Cancellable` 句柄。
  - `AfkListener` 移动检查：`runTaskTimer(0,1)` 改 `runRepeating`，
    停止时取消句柄。
  - `BedListener`：`runTaskLater(...,1)` 改 `runDelayed` 后再
    `runForEntity` 跳到玩家所属线程。
  - bStats `Metrics`：`java.util.Timer` 与提交用的 `new Thread` 全部
    改走适配层 `runAsyncRepeating`（6000/36000 ticks）+ `runGlobal` +
    `runAsync`，本插件不再自建线程。
- 构建依赖（`pom.xml`，均为 provided）：去掉 spigot-api 1.14.4，改为
  folia-api 1.21.4（在前，重复 Bukkit 类以 Folia 为准）+ paper-api
  1.21.4 + `io.github.xucy10:lmili-api:26.2-R0.3` 双依赖；编译目标
  Java 8 → 21（paper-api 1.21.4 要求）。EssentialsX 2.17.0 → 2.18.2
  并换 EssentialsX 官方 release 仓（旧 CI 仓与 spigot snapshots 仓
  已不可用/403），PlaceholderAPI 2.10.9 → 2.11.6。
- 新增 CI `.github/workflows/build-release.yml`（删上游 workflow）：
  JDK 25 + `mvn -B -ntp clean package -DskipTests`，发
  `target/Harbor-*.jar`。

## 已知限制（未改，如实记录）

- `Checker` 的异步重复任务仍按上游语义在异步上下文里读世界/玩家状态
  （`world.getPlayers()`、pose、权限等），未做逐 region 分发；
  `AccelerateNightTask` 的每 tick `world.setTime` 与 Afk 移动检查在
  LMili 上跑在统一调度（非 region tick 线程），与 Folia global
  scheduler 的 tick 对齐语义有差异。世界状态安全未完全区域化，
  实机验证时重点看夜晚跳过与 bossbar/actionbar 更新。
- 编译目标升到 Java 21 后，旧 Java/旧服务端不能再运行此 jar
  （LMili 本身要求 JDK 25，不受影响）。
- Essentials/PlaceholderAPI 仍是 softdepend，缺失时行为与上游一致。

## 验证

- 本地未跑构建（按流程用 CI 试错）：只做了静态核查——`lmili.json` 位置与
  内容、`mainClass` 为真实主类、workflow YAML 语法、调度调用点 grep 复核。
- CI：`.github/workflows/build-release.yml`，JDK 25，push `main` 与
  `workflow_dispatch` 均用 softprops 发 release jar
  （tag 为 dispatch 输入或 `build-<run_number>`）。
- 未做 LMili 实机运行验证。
