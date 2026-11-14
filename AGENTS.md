# 刊邮

改 `magazine-tracking/src` 或 `magazine-tracking/miniprogram` 的界面时，先读 `.cursor/rules/ui-design.mdc`。颜色用那份 12 级 token，输入框不小于 16px，热区不小于 44px，不写 `transition: all`，不加规则里列出的 AI 味装饰。

查询和验证的行为以 `magazine-tracking/README.md` 为准。界面改动不能改登录、限流和查单的请求路径。改完在 `magazine-tracking/` 跑规则里的自查命令，再跑 `npm test` 和 `node scripts/verify-site.mjs`。
