# 项目来源

本项目的原始代码来源于 **CFPilot**：

- 原项目仓库：https://github.com/xmwengxing/CFPilot

感谢原项目作者的开源贡献。本项目在原项目代码基础上进行后续调整与维护。

---

一、 使用须知
API Token 权限
在 Cloudflare 控制台 → API Tokens 创建自定义 Token，按下面三项勾选（分类都是 Account，权限级别都是 **Read/**Edit）：

权限项（控制台显示名）	级别	分类	用途
Account Settings	Read		读取账号列表（GET /accounts）
Workers KV Storage	Edit	Developer Platform	建 KV、读写部署清单与 CONFIG
Pages	Edit	Developer Platform	建/删 Pages 项目、上传内核、绑 KV、配环境变量、绑自定义域名
Account API Tokens	Read	Account & Billing	可选，仅用于显示 Token 有效期



二、在 CFPilot Android 应用中配置 Token

1. 打开 Cf-Edgetunnel。
2. 进入「凭据」页面。
3. 找到 Cloudflare API Token 输入框。
4. 粘贴刚才创建的完整 Token。
5. 点击检测账号。
6. 等待程序验证 Token，并读取 Cloudflare 账号信息。
7. 检查账号是否正确。
8. 等待程序列出该账号下的 KV 命名空间。
9. 如果已有 Cf-Edgetunnel 实例，确认选择的是正确的实例对应 KV。

注意：一个账号下如果存在多个 CF-Edgetunnel 实例，不要随意选择 KV。选错 KV 可能导致后续操作作用于其他实例。

三、开始自动部署

完成 Token 配置后：

1. 进入「部署」页面。
2. 选择部署方式。
3. 根据需要选择 Pages 或 Workers。
4. 按页面提示填写部署参数。
5. 开始部署并等待完成。


四、安全提醒

Cloudflare API Token 具有对应账号范围内的读写权限。请妥善保管，不要公开分享。

不要把 API Token、面板密码或其他凭据提交到 GitHub。

如果怀疑 Token 泄露，应立即撤销并重新创建。
