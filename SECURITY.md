# Security Policy — 安全政策

[中文](#中文) · [English](#english)

## 中文

### 请不要在公开 Issue 里报告安全漏洞

如果你发现 BarBar 存在安全漏洞（例如权限越界、更新签名校验绕过、本地数据泄露等），请**不要**提交公开 Issue 或在公开渠道披露细节。

请使用 GitHub 的私密漏洞报告通道提交：打开本仓库 **Security** 标签页，点击 [**Report a vulnerability**](https://github.com/imbbbbb/BarBar-support/security/advisories/new)，内容仅维护者可见。

建议包含以下信息：
- 漏洞描述与实际影响范围
- 详细复现步骤、macOS 版本与机型
- 受影响的 BarBar 版本号
- 修复建议（如有）及是否需要匿名致谢

### 处理流程

1. 收到报告后会在 3 个工作日内确认。
2. 复现并评估影响后，会在 14 天内反馈处理计划。
3. 修复版本与 Sparkle 更新源发布后，经报告者同意可在发布说明中致谢。
4. 修复版本发布前请勿公开披露（默认协调披露期为 90 天，特殊情况可协商）。

### 支持的版本

| 版本 | 安全修复支持 |
|---|---|
| 最新正式版（[Latest Release](https://github.com/imbbbbb/BarBar-support/releases/latest)） | ✅ |
| 历史旧版本 | ❌ 请升级至最新版 |

### 不在范围内的事项

- 需要攻击者已拥有本机管理员/当前登录会话控制权或物理接触 Mac 才能利用的情形
- 无实际安全影响的纯理论推演
- 已在 [README](README.md) 与[隐私政策](PRIVACY.md)中说明的已知行为：
  - 未购买 Apple Developer 公证导致的首次打开 Gatekeeper 提示
  - 用户主动开启辅助功能 / 屏幕录制权限后在说明范围内的正常系统调用

---

## English

### Please do not report security vulnerabilities in public Issues

If you discover a security vulnerability in BarBar (such as privilege escalation, update signature verification bypass, or local data exposure), please **do not** open a public Issue or share details publicly.

Instead, submit a private report via GitHub Security Advisories: go to the **Security** tab of this repository and click [**Report a vulnerability**](https://github.com/imbbbbb/BarBar-support/security/advisories/new). Only the maintainer can view it.

Please include:
- A clear description of the vulnerability and its impact
- Step-by-step reproduction instructions, macOS version, and Mac model
- Affected BarBar version(s)
- Suggested remediation (if any) and whether you wish to remain anonymous

### Disclosure process

1. Receipt will be acknowledged within 3 business days.
2. After reproducing and assessing severity, an initial remediation plan will be shared within 14 days.
3. Once a patched build is published via Releases and Sparkle appcast, credit can be included in the release notes with your consent.
4. Please refrain from public disclosure before a fix is released (default coordinated disclosure window: 90 days).

### Supported versions

| Version | Security fixes |
|---|---|
| Latest release ([Latest Release](https://github.com/imbbbbb/BarBar-support/releases/latest)) | ✅ |
| Older versions | ❌ Please update to the latest release |

### Out of scope

- Scenarios requiring prior local user/admin session compromise or physical access to the Mac
- Theoretical issues without demonstrable security impact
- Documented behaviors already covered in the [README](README.en.md) and [Privacy Policy](PRIVACY.en.md):
  - Gatekeeper prompts on first launch due to the absence of Apple Developer notarization
  - Expected Accessibility / Screen Recording API usage within the documented scope after user authorization
