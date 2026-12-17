# 社区 Bot 投稿规范

1. Fork 本仓库，在 `bots/<github-username>/<bot-slug>/` 新建 Bot 包。
2. 包标识必须是 `community/<github-username>/<bot-slug>`，作者必须与目录一致。
3. 必须包含 `manifest.json`、`capability.json`（能力卡：one_liner/handles 3–8/data_owned 数据归属与 readers/needs_member/examples 2–3，缺卡不注册，readers 不能声明读他人私人记忆）、`prompt.md`、`soul.md`、`rules.json`、`permissions.json`、`avatar.json`、`tests/cases.json`、`CHANGELOG.md` 和 `LICENSE`。
4. 不得包含可执行代码、容器或操作系统命令、凭据、用户数据，也不得要求绕过 Attentive Maid 权限。
5. 权限申请逐项写清工具、技能、数据范围和联网域名；默认只申请完成作用所需的最少权限。
6. 不得使用官方名称、官方标识或暗示官方背书。
7. 提交 Pull Request，说明作用、适用人群、权限理由、自测结果和许可证。

## 审核流程

- 自动校验目录、包结构、校验和与禁止文件。
- 维护者审核提示词注入、越权申请、敏感数据索取、危险操作和冒充官方问题。
- 审核通过后由维护者把包加入 `catalog.json` 并用社区仓库签名密钥签名；未通过审核的包不进入可下载目录。
- 有问题的已发布版本会被下架或发布修复版；客户端会提示户主更新或禁用，不静默删除本户数据。
