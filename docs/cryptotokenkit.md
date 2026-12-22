# CryptoTokenKit 平台约束

持久令牌扩展能让 `codesign` 使用远端密钥，并且能拿到完整的 signed attributes，这两点已在 macOS 27.2.1 上实测。令牌身份只在构建用户有图形登录会话时可用：用户已登录时，终端、LaunchAgent、SSH 会话都能用；用户注销后的 SSH 会话和 LaunchDaemon 都用不了。所以构建机必须让构建用户保持图形登录。

## 证据等级

每条结论标注来源，引用时不要把低等级的结论当事实用：

- **文档**：Apple 官方文档或 Apple 工程师在论坛的明确答复。
- **源码**：读过的开源代码。Apple 的开源版本可能落后于当前系统。
- **实测**：用验证原型亲手验证过，系统为 macOS 27.2.1（Apple silicon），仅有 Command Line Tools，没有 Xcode。会话类型的测试在两台这样的机器上做过。
- **二手**：第三方文档、论坛用户的描述、搜索摘要。
- **推断**：从其他事实推出来的，没有直接证据。

验证原型是一个只做转发和记录的最小令牌扩展，配一个持有测试私钥的本机签名进程和一张自签名证书。对照组是把同一张证书和私钥放进临时文件钥匙串。需要 Team ID 签名或受信任证书链的项目，用登录钥匙串里一张真实的 Developer ID Application 证书完成，文中标为「真实证书」。

## 工作机制

- 令牌扩展是一个沙盒化的 app extension，扩展点是 `com.apple.ctk-tokens`，驱动类在 `NSExtensionAttributes` 的 `com.apple.ctk.driver-class` 里声明。（实测）
- 用 `swiftc` 编译、ad hoc 签名的扩展可以注册和加载，App 不需要放在 `/Applications`，放在其他内置卷上也行。注册用 `lsregister -f <App>` 加 `pluginkit -a <appex>`。（实测）
- 持久令牌由容器 App 通过 `TKTokenDriver.Configuration.driverConfigurations` 创建令牌配置，写入 `TKTokenKeychainCertificate` 和 `TKTokenKeychainKey`。（文档：论坛 838830；实测）
- 写入配置的进程不需要常驻，写完退出后身份仍然可用。（实测）
- 对同一个实例再次写入配置后，随后的签名按新配置执行，可以用来更新证书或参数。（实测）
- 密钥的 `constraints` 把签名操作设为 `true` 时，签名不弹 PIN。（实测）
- 扩展按需启动，连续签名期间由同一个进程处理，空闲后退出，下次使用时重新启动。（实测：一次 Electron 构建的 251 次签名请求出自同一个进程，相隔约两分钟的下一次构建换了进程）
- 每个调用方进程都会触发一次 `tokenFor` 和 `createSession`，所以到服务端的连接要放在进程级复用，不能挂在令牌或会话对象上。（实测）
- 令牌转发本身的开销可以忽略：20 次 `codesign` 经令牌共 0.84 秒，经文件钥匙串共 0.99 秒，签名都在本机完成。（实测）
- 扩展能在自己的沙盒容器里读写文件，能连接本机回环地址。（实测）
- 扩展里用 `Logger` 写的日志可以用 `/usr/bin/log show --predicate 'subsystem == "…"'` 读到。（实测）

## 扩展能拿到什么数据

- `codesign` 签名时，系统先问扩展是否支持 `rsaSignatureMessagePKCS1v15SHA256`，被拒绝后再问 `rsaSignatureDigestPKCS1v15SHA256`。（实测）
- 只声明摘要级时，扩展收到 32 字节的摘要。（实测）
- 声明消息级时，扩展收到完整的 signed attributes，是一段以 `0x31` 开头的 DER，测试里是 472 字节。（实测）
- signed attributes 里包含：
  - `messageDigest`：CodeDirectory 的完整 SHA-256，等于 `codesign -dvvv` 输出的 `CandidateCDHashFull`。
  - OID `1.2.840.113635.100.9.2`：哈希算法加同一个完整哈希。
  - OID `1.2.840.113635.100.9.1`：一个 plist，`cdhashes` 数组里是截断到 20 字节的 CDHash，等于 `codesign -dvvv` 输出的 `CDHash`。
  - `signingTime`。加不加 `--timestamp` 都有。

  （实测）
- 每个 Mach-O 架构切片产生一次签名请求，双架构二进制是两次。一个不含业务代码的 Electron 45.8 应用（arm64）一次构建是 251 次。（实测）
- `productsign` 交给令牌的算法和数据形态未知。（未验证）

## 身份查找

- `codesign -s` 用证书 SHA-1、完整通用名、通用名前缀都能找到令牌身份。（实测）
- `security list-smartcards` 和 `security export-smartcard` 能列出令牌及其身份。（实测）
- `security find-identity` 不列出令牌身份，带不带 `-p codesigning` 都一样。对照组里同样不受信任的文件钥匙串身份会出现在「Matching identities」里，所以原因是令牌，不是证书不受信任。（实测）
- `find-identity` 用的是旧式的 `SecIdentitySearchCreateWithPolicy`，其实现里没有令牌相关的逻辑。（源码）
- `security find-certificate` 也找不到令牌里的证书。（实测）
- 证书链受信任时结论不变：把真实证书经令牌发布后，`find-identity -v` 里这张证书的行数没有增加。（实测，真实证书）
- 同一张证书同时在登录钥匙串和令牌里时，`codesign -s <SHA-1>` 把签名请求发给了令牌，没有用钥匙串里的私钥。（实测，真实证书，只观察了一次）
- `codesign --keychain <文件钥匙串>` 不搜索令牌身份，报 `no identity found`。会给 `codesign` 传 `--keychain` 的构建工具因此用不了令牌身份。（实测，真实证书）

## 会话类型

| 运行环境 | 结果 | 依据 |
|---|---|---|
| 图形登录会话里的终端（Aqua） | 可用 | 实测 |
| 图形域的 LaunchAgent（`gui/<uid>`） | 可用 | 实测 |
| 用户域的后台任务（`user/<uid>`，会话类型 Background，用户已图形登录） | 可用 | 实测 |
| GitHub 托管的 macOS runner | 可用 | 二手：kms-codesign 的 CI 在 macos-15 和 macos-latest 上通过 |
| SSH 会话，用户已图形登录 | 可用，包括在 SSH 里注册扩展、写令牌配置、签名 | 实测，在两台 macOS 27.2.1 的机器上各跑了一遍 |
| SSH 会话，用户已注销（开机后登录过） | 不可用 | 实测，见下 |
| LaunchDaemon（系统域，以构建用户身份运行） | 不可用 | 实测，见下 |

- 用户域的 `ctkd` 是 LaunchAgent，允许在 Aqua、LoginWindow、Background 三种会话里加载；系统域另有一个以 `_ctkd` 用户运行的 `ctkd` 实例。（实测：读取 launchd 配置）
- SSH 会话的会话类型是 Background，用户已图形登录时通过。
- 用户注销后，同一个 SSH 用户的 `gui/<uid>` 域消失，`user/<uid>` 域还在。这时：（实测）
  - 注销前发布的令牌不再可见：`security list-smartcards` 报 -25308（不允许用户交互），`codesign` 报 `no identity found`，没有请求到达令牌。
  - 重新登记也不行：宿主能写入令牌配置，但系统启动不了扩展，`ctkd` 的日志是 `Failed to start plugin; pkd returned an error` 和 `failed to sync with UserManagement`。
- LaunchDaemon 在系统域里运行，即使 `UserName` 设为构建用户、该用户已图形登录并且令牌已发布，也看不到令牌：`security list-smartcards` 报 -25291（没有可用的钥匙串），`codesign` 报 `no identity found`。（实测）
- 开机后从未登录过的情况没有单独测，预计不会比注销后更宽松。（推断）
- 把任务装进 `user/<uid>` 域时，plist 必须声明 `LimitLoadToSessionType` 为 `Background`，否则报错 5。（实测）

## 客户端凭据存放

扩展在沙盒里，下表是它能用来存取客户端凭据的位置。图形会话和 SSH 会话（用户已图形登录）下结果相同。

| 位置 | 结果 | 条件 | 依据 |
|---|---|---|---|
| 扩展自己的沙盒容器 | 可用 | 无 | 实测 |
| Secure Enclave 密钥（CryptoKit） | 可用。宿主生成的密钥，扩展拿到它的不透明表示后能用来签名；扩展自己也能生成 | 无，ad hoc 签名也行 | 实测 |
| App Group 容器 | 可用。宿主写入的文件扩展能读到 | Team ID 签名，宿主和扩展都声明 `com.apple.security.application-groups`，组标识以 Team ID 开头；不需要 provisioning profile | 实测，真实证书 |
| 数据保护钥匙串 | 没有 provisioning profile 时不可用；带 profile 的情况未验证 | 需要 `keychain-access-groups`，而它需要 provisioning profile | 实测，真实证书 |

- 没有 `keychain-access-groups` 时，写数据保护钥匙串返回 -34018（缺少 entitlement）。（实测）
- 加上 `keychain-access-groups` 但没有 provisioning profile 时，系统拒绝启动扩展，日志是 `no eligible provisioning profiles found`，`codesign` 一侧只看到签名失败。（实测，真实证书）
- CryptoKit 的 Secure Enclave 密钥不在钥匙串里，没有对应的 `SecIdentity`，不能直接当 TLS 客户端证书用。（推断）
- CryptoKit 创建 Secure Enclave 密钥时，默认的访问控制是 `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`，即开机后首次解锁之前不可用。原型用的就是默认值。（源码：SDK 里 CryptoKit 的接口文件）
- 用户注销后，Secure Enclave 密钥无法生成，错误是 -25308。（实测）App Group 容器在这种状态下没有测，因为扩展本身已经起不来。

## 钥匙串里私钥的访问控制

- 登录钥匙串里的 Developer ID 私钥，`codesign` 签名成功。测试时没有观察屏幕，不确定当时有没有出现授权弹窗并被放行。另一个用同一张 Developer ID 证书签名的进程通过 `SecKeyCreateSignature` 使用它时，在禁止弹窗的条件下被拒绝，错误是 -25293（`CSSMERR_CSP_OPERATION_AUTH_DENIED`）。（实测，真实证书）
- 不禁止弹窗时，授权由用户在系统弹窗里完成，放行后那一次签名成功，签名能用证书公钥验证；随后在禁止弹窗的条件下再试，仍被拒绝。（实测，真实证书）
- 由此推断用户选的是单次「允许」，并且它只对那一次使用有效。测试时没有观察屏幕，按钮是从结果反推的。（推断）
- 「始终允许」没有测。

程序自己导入私钥时不需要任何弹窗。用测试密钥和一个不在搜索列表里的临时钥匙串实测，签名工具用 Developer ID 签名，全程禁止弹窗：（实测）

| 情形 | 结果 |
|---|---|
| 工具用 `SecItemImport` 导入 p12，访问对象的受信任列表传空（只含调用方自己），密钥属性只列永久和敏感 | 导入成功 |
| 导入它的工具用这把私钥签名 | 成功，签名验证通过 |
| 导入它的工具尝试导出这把私钥 | 失败，-25316，不可导出 |
| 重新编译出的另一个二进制，标识符和签名证书不变 | 成功。访问权限跟随代码签名身份，不跟随二进制内容，升级后仍然有效 |
| 同一个二进制改成 ad hoc 签名 | 被拒绝，-25293 |
| 对照：私钥由 `security import` 导入，再由该工具使用 | 被拒绝，-25293 |

- 所以服务端需要一个稳定的签名身份（固定的标识符加 Team ID 证书），并且自己完成导入。
- 这组测试用的是临时钥匙串和测试密钥，没有在登录钥匙串里对真实私钥重复。

## 真实证书的完整链路

令牌发布真实的 Developer ID Application 证书，`codesign` 的请求经扩展到本机签名进程，签名进程通过 `SecKeyCreateSignature` 调用登录钥匙串里的私钥，私钥没有导出。（实测，真实证书）

- `codesign --options runtime` 成功，签名请求到达令牌一次，是消息级的 472 字节载荷，其中的完整 CodeDirectory 哈希与产物一致。
- 产物有三级证书链（Developer ID Application、Developer ID Certification Authority、Apple Root CA）和 Team ID，通过 `codesign --verify --strict`。
- `spctl` 的判定是 `Unnotarized Developer ID`：系统认可它是 Developer ID 签名，只差公证。
- 这次测试里服务端和构建机是同一台机器，网络一段是本机回环。

## 构建工具

| 工具 | 结果 | 依据 |
|---|---|---|
| `codesign` | 可用，含 `--options runtime` 和 `--timestamp` | 实测 |
| Electron Builder 27.0.0-alpha.17 | 配置自定义签名器后可用；默认的身份发现找不到令牌身份 | 实测，见下 |
| Electron Builder 26.18.1 | 不可用：没有钥匙串身份时不调用自定义签名器，应用保持未签名 | 实测，见下 |
| `productsign`、`pkgbuild --sign` | 无法用自签名证书判定 | 实测：对照组同样被拒绝 |
| Xcode | 未验证 | 本机没有 Xcode |

- Electron Builder 靠 `security find-identity -v` 的输出发现身份，令牌身份不在其中，v27 也是如此，仓库里没有任何令牌或智能卡相关的代码。（源码：`macCodeSign.ts`）
- v27 从 27.0.0-alpha.13 起，找不到钥匙串身份时仍会调用 `mac.sign` 指定的自定义签名器，不带身份。v26 在这种情况下直接跳过签名。（源码：变更日志的 PR 10444、`macPackager.ts`；实测）
- 实测的做法：`mac.sign` 指向一个模块，模块里用证书 SHA-1 调用 `@electron/osx-sign`，并把 `identityValidation` 设为 `false`。Electron Builder 27.0.0-alpha.17 在 `forceCodeSigning` 开启时构建成功，产物通过 `codesign --verify --deep --strict`，签名全部经由令牌。（实测）
- 同一份配置在 26.18.1 上构建也报告成功，但自定义签名器没有被调用，产物仍是 Electron 自带的 ad hoc 签名。（实测）
- 两次实测都用 `CSC_IDENTITY_AUTO_DISCOVERY=false` 模拟「钥匙串里没有可用身份」，因为测试机的钥匙串里有别的有效身份。钥匙串里有其他有效身份时，Electron Builder 会把它交给自定义签名器，签名器必须忽略传入的身份。（实测）
- 截至 2026-12-17，v27 仍是预发布版本，最新正式版是 26.18.1。（实测：查询发布列表）
- `productsign` 要求「安装包签名身份」，自签名证书无论有没有 Developer ID Installer 的扩展用途都被拒绝，要用真实的 Developer ID Installer 证书才能测。（实测）
- SignPath 和 DigiCert 的文档都把 `productsign` 列为支持的工具。（二手）
- 搜索摘要称 Apple 论坛 744992 说 Xcode 13 起支持硬件身份，做法是手动签名并把签名身份设为证书 SHA-1。原帖未能读取。（二手）

## 已知的坑

- 签名服务不可达时，`codesign` 只报 `errSecInternalComponent`，不带任何原因。排查要靠扩展自己的日志，宿主需要提供构建前预检命令。（实测）
- `zsh` 里 `log` 是内建命令，读统一日志要写完整路径 `/usr/bin/log`。（实测）
- 扩展首次运行后会留下沙盒容器 `~/Library/Containers/<扩展的 bundle id>`，注销扩展不会删除它。（实测）
- `Info.plist` 里不能设置 `NSExtensionPrincipalClass`，否则扩展能启动但 CryptoTokenKit 无法与它通信。（二手：kms-codesign 源码注释；原型没有设置它）
- 缺少 Developer ID G2 中间证书时，身份不出现在 `find-identity -v` 里，`codesign` 警告 `unable to build chain to self-signed root` 并报 `errSecInternalComponent`。把中间证书放进搜索列表里的任一钥匙串即可，下载地址在证书的 Authority Information Access 扩展里。（实测，真实证书）
- `ctkd` 重启后，容器 App 进程里已有的 `TKTokenDriverConfiguration` 对象失效，只有重启该进程才能恢复。宿主不常驻就不受影响。（二手：论坛 820940 的搜索摘要）
- 在容器 App 里调用 `driverConfigurations` 可能无限阻塞，从新启动的辅助进程调用则正常，原因未明。原型里从 App 的主可执行文件调用没有遇到。（二手：论坛 838830，macOS 26.4.1）

## 待验证项

| 问题 | 需要什么 |
|---|---|
| 用户已图形登录但屏幕锁定时能否使用 | 锁屏后经 SSH 测一次 |
| 内嵌 provisioning profile 后，扩展能否使用数据保护钥匙串 | 一份 Developer ID provisioning profile |
| 对钥匙串里已有的私钥，授权弹窗里选「始终允许」之后是否免弹窗 | 用户在钥匙串授权弹窗里选「始终允许」，这会永久改动私钥的访问控制 |
| `productsign` 能否使用令牌身份，传给扩展的是什么 | 真实的 Developer ID Installer 证书 |
| Xcode 能否使用令牌身份 | 安装 Xcode |
| 令牌配置在注销后重新登录、重启之后是否还在 | 注销再登录，或重启测试机；「宿主不常驻」依赖这一点 |
