# Zhihu Operations Skill

一个给 AI 助手用的知乎运营 Skill，把两套在真实账号上跑通的流程写成了可复用的操作手册：知乎每日例行（创作打卡、回答与评论的发布和核验），以及知乎盐选故事投稿的编辑器避坑流程。

An agent skill for operating a Zhihu account, distilled from two workflows verified end to end on a real account: the daily routine (creator check-in, publishing answers and comments with read-back verification) and the Zhihu Yanxuan story submission flow.

## 它解决什么问题

- **盐选编辑器假保存**：直接逐节往盐选编辑器里填正文，编辑器显示有字、草稿显示已存云端，重载后却只剩最后一段。本 Skill 给出跑通的解法：先把全文暂存到知乎专栏草稿，再整篇粘贴回盐选编辑器，存草稿后必须重载核验首尾两节都在，确认完整才申请签约。
- **发布不核验**：点完发布就报成功是不可靠的。本 Skill 要求每篇发布后重开问题页，核对回答数加一且内容可见，才算发布成功。
- **批量运营被平台标记**：固定篇数配额、整齐的发布节奏、模板化措辞、每篇挂同一个域名链接，这一套组合曾让真实账号被知乎标记为批量 AI 生成内容并折叠。本 Skill 把这条教训写成了硬规则：不设固定配额、每批发布前经账号主人批准、AI 辅助如实声明、只写本人确实知道的内容。

## 仓库结构

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Skill 核心操作规程（停止条件、审批门、每日例行、盐选投稿防丢稿、日报格式） |
| `skill.yaml` | Skill 元数据清单（`name`、`title`、`description`、`category`） |
| `.github/workflows/ci.yml` | 自动化校验 `skill.yaml` 字段完整性、文档非空与本地绝对路径/凭据卫生 |
| `LICENSE` | [MIT License](LICENSE) |

## 使用方法

- **Agent Skill 宿主**：将 `SKILL.md` 与 `skill.yaml` 放入支持自定义 Skill 的 AI 助手目录（如兼容 `SKILL.md` 规范的本地工作区或自定义 Skill 目录），搭配浏览器操作能力（Playwright / Browser MCP）即可按规程执行。
- **通用对话/Prompt 模式**：也可以直接将 `SKILL.md` 内容作为操作规程提供给任意具备浏览器交互能力的 AI 助手。

## 安全边界

- 遇到滑块验证码、登录失效、操作频繁警告或安全警告，立即停手，交账号主人本人处理，绝不绕过。
- 发布审批只认主人看过的确切文本，改稿要重新批准，批准不跨批次、不跨天。
- 本项目与知乎官方无关。使用时请遵守知乎社区规范，运营风险由使用者自行承担。

## License

[MIT License](LICENSE)
