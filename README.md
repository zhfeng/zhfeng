**支持开源 / Support my work:** [爱发电（国内）](https://ifdian.net/a/zhfeng) · [Patreon (International)](https://patreon.com/zhfeng)

[English](#english) · [中文](#中文)

## English

Hi, I’m **Zheng Feng (冯征)**, an Apache Camel committer and former Principal Software Engineer at Red Hat. I spent **17 years at Red Hat working on open source**, first on JBoss Transactions and Narayana, then on Apache Camel and Camel Quarkus. My work has focused on making Java applications more reliable: recovering transactions after failures, testing database integrations, and catching regressions before release.

### Selected contributions

- **Narayana and Quarkus core:** Fixed a [failure when restoring transaction state during recovery](https://github.com/jbosstm/narayana/pull/935), added [JDBC-backed transaction logs to Quarkus Narayana JTA](https://github.com/quarkusio/quarkus/pull/31729), and added [an option to enable transaction recovery](https://github.com/quarkusio/quarkus/pull/28025).
- **Apache Camel and Camel Quarkus:** Added [Camel JTA support on Quarkus](https://github.com/apache/camel-quarkus/pull/1411) and [SQL transaction integration tests](https://github.com/apache/camel-quarkus/pull/2655). In Camel itself, I fixed [escaped-quote handling in Bindy CSV parsing](https://github.com/apache/camel/pull/18066).
- **Quarkiverse:** I maintain extensions including MyBatis, Fory, Pooled JMS, and ShardingSphere JDBC. I added [hot reload for MyBatis XML mappers](https://github.com/quarkiverse/quarkus-mybatis/pull/607) and [JSON code-generation tests for Fory](https://github.com/quarkiverse/quarkus-fory/pull/215).
- **DeerFlow:** I added the [GitHub webhook channel](https://github.com/bytedance/deer-flow/pull/3754). More recently, I’ve been helping the DeerFlow organization maintain its extension ecosystem. I helped [set up the Trajectory repository and maintainer access](https://github.com/deer-flow/deer-flow-devops/pull/37), get its [import PR’s integration tests running](https://github.com/deer-flow/deerflow-extension-trajectory/pull/1) without changing shared CI, and [set up TinyFish’s repository](https://github.com/deer-flow/deer-flow-devops/pull/39) for its author to maintain.

### Contributions in numbers

| Project | Merged PRs I authored |
| --- | ---: |
| Apache Camel / Camel Quarkus | 97 / 196 |
| Narayana | 112 |
| Quarkus core | 11 |
| Quarkiverse: MyBatis / Fory / Pooled JMS / ShardingSphere JDBC | 105 / 33 / 86 / 39 |
| DeerFlow / DeerFlow DevOps | 20 / 38 |
| **Total across 10 selected public repositories** | **737** |

*GitHub snapshot as of December 18, 2026. These counts do not include reviews, maintainer coordination, or work outside the repositories listed here.*

### Support my work

I was laid off from Red Hat in 2026 after 17 years there. I’m continuing my open-source work independently.

If my work helps you or your team, you can support my open-source maintenance:

- International: [Patreon](https://patreon.com/zhfeng)
- Mainland China: [爱发电](https://ifdian.net/a/zhfeng)

Your support gives me more time to fix regressions, test compatibility across releases, and help extension authors get their work into users’ hands. This is support for my individual work, not an official fundraiser for any of these projects.

---

## 中文

你好，我是 **冯征（Zheng Feng）**，Apache Camel Committer，曾任红帽首席软件工程师。我在红帽做了 **17 年开源工作**，早期参与 JBoss Transactions 和 Narayana，后来参与 Apache Camel 和 Camel Quarkus。我主要做的是让 Java 应用在生产环境里更可靠：故障后能恢复事务，数据库集成经过验证，兼容性问题能在发布前被发现。

### 代表性贡献

- **Narayana 和 Quarkus 核心：** 修复了[恢复事务状态时的故障](https://github.com/jbosstm/narayana/pull/935)，为 Quarkus Narayana JTA 加入 [JDBC 事务日志支持](https://github.com/quarkusio/quarkus/pull/31729)，并增加了[启用事务恢复的配置项](https://github.com/quarkusio/quarkus/pull/28025)。
- **Apache Camel 和 Camel Quarkus：** 为 Quarkus 增加了 [Camel JTA 扩展](https://github.com/apache/camel-quarkus/pull/1411)和 [SQL 事务集成测试](https://github.com/apache/camel-quarkus/pull/2655)，也修复了 [Camel Bindy 解析 CSV 转义引号的问题](https://github.com/apache/camel/pull/18066)。
- **Quarkiverse：** 维护 MyBatis、Fory、Pooled JMS 和 ShardingSphere JDBC 等扩展。为 MyBatis 加入了 [XML mapper 热重载](https://github.com/quarkiverse/quarkus-mybatis/pull/607)，也为 Fory 补充了 [JSON 代码生成测试](https://github.com/quarkiverse/quarkus-fory/pull/215)。
- **DeerFlow：** 为主项目增加了 [GitHub Webhook Channel](https://github.com/bytedance/deer-flow/pull/3754)。近期也在协助 DeerFlow 组织维护扩展生态：帮 Trajectory [建仓和配置维护权限](https://github.com/deer-flow/deer-flow-devops/pull/37)，让[导入 PR 的集成测试](https://github.com/deer-flow/deerflow-extension-trajectory/pull/1)在不修改通用 CI 的情况下跑通；也协助 [TinyFish 建仓](https://github.com/deer-flow/deer-flow-devops/pull/39)，由原作者继续维护。

### 贡献数据

截至 2026 年 12 月 18 日，上表这 10 个公开仓库有 **737 个由我发起并已合并的 PR**：Camel 和 Camel Quarkus 293 个，Narayana 112 个，Quarkus 核心和四个 Quarkiverse 扩展 274 个，DeerFlow 和 DevOps 58 个。不包括代码评审、维护协调或其他仓库的贡献。

### 支持我的开源维护

2026 年，在红帽工作 17 年后，我被裁员了。我现在以独立贡献者的身份继续做开源。

如果这些项目对你或你的团队有帮助，欢迎支持我的开源维护：

- 国内：[爱发电](https://ifdian.net/a/zhfeng)
- 海外：[Patreon](https://patreon.com/zhfeng)

赞助能让我投入更多时间修复回归、验证版本兼容性，也能帮助扩展作者把项目交到用户手里。这是对我个人维护工作的支持，不是这些项目的官方募款。

<details>
<summary>GitHub stats / GitHub 统计</summary>

![Zheng Feng's GitHub stats](https://github-readme-stats.vercel.app/api?username=zhfeng&show_icons=true&theme=gruvbox_light)
![Most-used languages](https://github-readme-stats.vercel.app/api/top-langs/?username=zhfeng&theme=gruvbox_light&langs_count=3)

</details>
