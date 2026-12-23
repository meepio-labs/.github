# Meepio · 米欧工坊

我喜欢玩 Dota 2，给这个组织取名时，想到的是米波（Meepo）和小精灵（Io）。米波的分身可以分头行动，小精灵则用一根线把自己和队友连起来。把 Meepo 的最后一个字母换成 Io，就有了 **Meepio**。中文名「米欧」也各取了两个英雄名字里的一个音。

这两个英雄让我想到做分布式系统时常遇到的问题：每个服务都能独立运行，可一旦要一起完成一件事，就得解决配置怎么同步、调用怎么发起、两边的结果怎么核对。米欧工坊里的这些项目，就是从这些问题做起的。

## 项目

| 项目 | 解决的问题 |
| --- | --- |
| [Kaer 配置中心](https://github.com/meepio-labs/kaer-config) | 把一批配置先发布给灰度实例，再推向全量。Java 和 Spring 应用可以动态刷新配置，并上报已安装的版本。 |
| [RaceRPC · 飞驿](https://github.com/meepio-labs/racerpc) | 让 Java、Go、Node.js 和 Python 服务按同一份 Protobuf 契约互相调用。仓库里有可以跑通的提供方和消费方示例。 |
| [Aegis ID · 分布式发号器](https://github.com/meepio-labs/aegis-id) | 为高并发业务生成趋势递增 ID：DB 负责低频授权，Redis 只在授权范围内拆段，SDK 在 JVM 本地双缓冲发号；支持 UNIQUE_TREND 与 STRICT_CONTIGUOUS 两种模式。 |
| [实时对账平台](https://github.com/meepio-labs/validation-platform) | 将业务结果和计算依据关联起来，按规则核对并追踪差异，支持双边对账和灰度期间的采样验证。 |

## 接下来

计划开发注册中心，关注服务实例如何注册、调用方如何发现可用实例，以及实例下线后如何更新。欢迎在对应项目的 Issues 里交流实际使用场景。
