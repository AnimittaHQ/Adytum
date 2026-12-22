# 参考资料

同类方案都用 CryptoTokenKit 持久令牌扩展把 `codesign` 的签名请求转发到远端，说明这条路线可行。它们的文档都没有说明无头环境下的行为。

## 同类方案

| 方案 | 形态 | 值得参考的地方 |
|---|---|---|
| [kms-codesign](https://github.com/MarshallOfSound/kms-codesign) | 开源 GitHub Action，密钥在 Cloud KMS | 最小可读实现：宿主写完配置即退出、ad hoc 签名、只声明摘要级算法。CI 在 GitHub 托管的 macOS runner 上通过 |
| [SignPath](https://docs.signpath.io/crypto-providers/macos) | 商业服务 | 要求宿主 App 保持运行；证书最多 20 秒后出现；恢复手段是 `killall ctkd`；需要预装 Developer ID G2 中间证书 |
| [DigiCert Software Trust Manager](https://docs.digicert.com/en/software-trust-manager/tools/cryptographic-libraries-and-frameworks/cryptotokenkit.html) | 商业服务 | 宿主是 GUI App，同时可作命令行使用；用 `security export-smartcard` 查身份；文档覆盖 [`codesign` 和 `productsign`](https://docs.digicert.com/en/software-trust-manager/signing-tools/apple-signing.html) |
| [Palo Alto Code Sign Manager](https://docs.paloaltonetworks.com/trust-protection-foundation/Docs/26.2/TopNav/Content/CodeSigning/r-codesigning-tkdriverconfig.php) | 商业产品 | 命令行有 `checklogin`（供构建前预检）和 `sync`（同步钥匙串与服务端） |

Apple 的 cloud-managed Developer ID 证书同样让私钥不落地，但签名发生在 Xcode 的导出流程里，直接调用 `codesign` 的工具用不上。

## Apple 文档

- [Revoking privileges](https://developer.apple.com/help/account/reference/revoking-privileges)：Developer ID 证书不能在开发者账号里吊销，需发邮件到 product-security@apple.com。
- [Create Developer ID certificates](https://developer.apple.com/help/account/certificates/create-developer-id-certificates/)：每类上限 5 张；吊销后已安装的应用也无法启动。
- [Certificates 概览](https://developer.apple.com/support/certificates)：证书过期与吊销的不同后果。
- [CryptoTokenKit](https://developer.apple.com/documentation/cryptotokenkit)

## Apple 开发者论坛

- [TKTokenSession not used](https://developer.apple.com/forums/thread/781280)：令牌身份不显示在钥匙串访问里，但 `codesign -s <SHA-1>` 能用。
- [Exposing cloud-backed signing identities with CryptoTokenKit](https://developer.apple.com/forums/thread/838830)：Apple 工程师确认「持久令牌扩展转发到远端」是预期架构，令牌配置应由容器 App 创建。
- [Persistent token extension + SSH PKCS#11](https://developer.apple.com/forums/thread/723264)：持久令牌配合 `ssh-keychain.dylib` 不工作，未解决。
- [Signing code with a hardware-based code-signing identity](https://developer.apple.com/forums/thread/744992)：未能直接读取，只有搜索摘要。
- [TKTokenDriverConfiguration 在 ctkd 重启后失效](https://developer.apple.com/forums/thread/820940)：未能直接读取，只有搜索摘要。
- [How do you codesign with a SmartCard](https://developer.apple.com/forums/thread/726554)：未能读取。搜索摘要称其中有 `find-identity` 列出智能卡身份的例子，与本项目对持久令牌的实测结果相反，值得核对。

## 源码

[apple-oss-distributions/Security](https://github.com/apple-oss-distributions/Security)，读的是 Security-61901.0.87.0.1：

- `OSX/libsecurity_codesigning/lib/signer.cpp`：`codesign` 用 `CMSEncoder` 生成签名，加入签名时间和代码签名哈希属性。
- `OSX/libsecurity_smime/lib/cmssiginfo.c`：有 signed attributes 时，对编码后的属性调用 `SEC_SignData`。
- `OSX/libsecurity_smime/lib/cryptohi.c`：`SEC_SignData` 以消息级算法调用 `SecKeyCreateSignature`。
- `SecurityTool/macOS/identity_find.m`：`security find-identity` 用 `SecIdentitySearchCreateWithPolicy` 枚举身份。

[electron-userland/electron-builder](https://github.com/electron-userland/electron-builder)：

- `packages/app-builder-lib/src/codeSign/mac/macCodeSign.ts`：身份发现只解析 `security find-identity -v` 的输出。
- `packages/app-builder-lib/src/macPackager.ts`：v27 在找不到钥匙串身份时仍调用自定义签名器；26.18.1 的同一处直接返回，不签名。
- [PR 10444](https://github.com/electron-userland/electron-builder/pull/10444)：引入上述行为的改动，随 27.0.0-alpha.13 发布。

[electron/osx-sign](https://github.com/electron/osx-sign)：

- `src/util-identities.ts`：`identityValidation` 为 `false` 时直接使用传入的身份。
