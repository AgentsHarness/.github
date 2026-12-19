<p align="center">
  <img src="capri.png" width="76" alt="Capri">
</p>
<h1 align="center">AgentsHarness</h1>
<p align="center">
  <strong>Capri · 轻量级的多 Agent 远程协作平台</strong><br>
  在自己的电脑上运行 Agent，用电脑或手机浏览器跟进任务。
</p>
<p align="center">
  <a href="https://agents.benins.cn/harness/">访问官网</a> ·
  <a href="https://github.com/AgentsHarness/capri-host/releases/latest">下载 Capri</a> ·
  <a href="https://github.com/AgentsHarness/capri-host/blob/main/docs/runtimes.md">接入 Agent</a> ·
  <a href="https://github.com/AgentsHarness/capri-hub#部署中继">自建中继</a>
</p>

AgentsHarness 希望让不同的编程 Agent 能够远程接入、协同工作。我们的第一个项目 **Capri** 已支持 **Pi、Grok Build、Codex 和 DeepSeek Harness**。

出门前，让一个 Agent 排查搜索结果错乱的原因，另一个补回归测试。路上用手机查看改动、确认测试命令，回到电脑上继续审阅同一段对话。

<p align="center">
  <img src="screenshot.png" width="76%" alt="Codex 浅色主题：在电脑上跟进两个子 Agent 的分工和代码改动">
  <img src="grok-approval.png" width="22%" alt="Grok 深色主题：在手机上审批回归测试命令">
  <br>
  <sub>左：Codex 主题 · 并行任务与代码差异　｜　右：Grok 主题 · 手机审批。实际界面，示例数据。</sub>
</p>

## 从一台电脑开始

1. 在项目所在的电脑上装好至少一款 Agent，确认它能在终端中正常工作。
2. [下载 Capri Host](https://github.com/AgentsHarness/capri-host/releases/latest)，启动后打开 <http://localhost:8765>。Pi 和 Grok Build 会自动探测；使用 Codex 或 DeepSeek Harness 时，在「设置 → Agent 运行时」填入 `codex` 或 `dsh` 的命令名或路径，保存并重启 Host。
3. 新建对话，选择 Agent 和项目目录，发送第一条任务。

**只在本机使用，到这里就够了。** Host 的发布包已内置网页，一个服务进程、一个端口，无需单独部署前端、数据库或中继。

## 三端如何协作

```text
本机直连   浏览器（Host 内置 FE） ↔ Host ↔ Agent
远程中继   浏览器（独立部署 FE）  ↔ 自建 Hub ↔ 多台 Host ↔ 各自的 Agent
```

| 你想做什么 | 从这里开始 | 职责 |
| --- | --- | --- |
| 在自己的电脑上运行任务 | [Capri Host](https://github.com/AgentsHarness/capri-host) | 启动 Agent，管理会话，访问本机文件和 Git 工作区 |
| 在电脑和手机上操作 | [Capri FE](https://github.com/AgentsHarness/capri-fe) | 查看实时输出、审批工具调用、审阅差异，无需安装手机应用 |
| 跨网络连接多台电脑 | [Capri Hub](https://github.com/AgentsHarness/capri-hub) | 管理配对、访问权限和消息转发，不执行命令 |

> **使用中继，必须在自己的服务器上部署 Capri Hub。** Hub 不含网页，需要另行部署 FE。每台 Host 主动连接 Hub，无需把项目所在电脑的端口暴露到公网。[部署与配对 →](https://github.com/AgentsHarness/capri-hub#部署中继)

## 轻量体现在哪里

- **少传大段日志。** 经 Hub 回看历史时，默认先传对话和工具摘要。展开一条才取它的正文，也可以一次补齐当前视图。[试试精简回放](https://agents.benins.cn/harness/#lightweight)
- **少绕一段路。** 在 Hub 的设备列表选中本机时，浏览器会优先尝试直连，失败再走中继。
- **不必让所有会话常驻。** Host 最多保留两个空闲 Pi 进程，空闲满两分钟后回收。下次发消息时从原生会话恢复。

## 一起协作

- **并行开发**：新对话可使用独立的 Git worktree，让两个 Agent 同时修改同一仓库的不同分支。分开查看差异、暂存和提交。
- **跨设备接手**：关掉浏览器后，任务继续在 Host 上运行。重新连接可以查看子 Agent、后台任务和待审批请求，具体操作取决于当前 Agent。
- **按会话分享**：Hub 管理员可为指定会话生成只读访客链接，设置有效期或提前撤销，无需分享整台设备的访问权限。

## 参与项目

想接入新的 Agent？从 [会话协议与最小驱动](https://github.com/AgentsHarness/capri-host/blob/main/docs/capri-protocol.md) 开始。反馈问题请在对应仓库提交 Issue，注明系统、版本、Agent 和连接方式，隐去密钥及私人会话内容。

Capri 的三个项目均采用 MIT 许可。
