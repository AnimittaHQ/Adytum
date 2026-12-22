# Spec Delta

## Purpose

令牌扩展让构建机上的 `codesign` 把服务端授权的签名身份当作本机身份使用：系统把签名请求交给扩展，扩展转发给服务端并把签名交还。扩展不持有 Developer ID 私钥。

## ADDED Requirements

### Requirement: 发布服务端授权的身份
同步之后，构建机上 SHALL 存在一个持久令牌，其中每个服务端授权的身份对应一张证书和一个只可用于签名的密钥引用。这些身份 MUST 能被 `codesign -s` 用证书 SHA-1 或通用名找到，使用时 MUST NOT 要求输入 PIN。

#### Scenario: codesign 能找到身份
- **WHEN** 构建机已同步，构建用户在图形登录会话里运行 `codesign -s <证书 SHA-1>`
- **THEN** `codesign` 找到该身份并向扩展发起签名

#### Scenario: 宿主退出后仍可用
- **WHEN** 宿主完成同步并退出
- **THEN** 之后运行的 `codesign` 仍能使用这些身份

### Requirement: 转发签名请求
扩展 SHALL 把系统交来的签名请求连同密钥标识和算法发给服务端，并把服务端返回的签名交还系统。产物 MUST 通过 `codesign --verify --strict`。

#### Scenario: 签名一个二进制
- **WHEN** 构建用户用令牌身份对一个 Mach-O 二进制运行 `codesign`
- **THEN** `codesign` 成功，产物通过 `codesign --verify --strict`，证书链里的叶证书是服务端的那张证书

#### Scenario: 经 SSH 触发
- **WHEN** 构建用户已图形登录，`codesign` 在该用户的 SSH 会话里运行
- **THEN** 签名同样成功

### Requirement: 优先使用消息级算法
扩展 SHALL 同时声明支持 RSA PKCS#1 v1.5 SHA-256 的消息级和摘要级签名算法，使系统在代码签名时把完整的 signed attributes 交给它。其他算法 MUST 被声明为不支持。

#### Scenario: codesign 走消息级
- **WHEN** `codesign` 用令牌身份签名
- **THEN** 服务端收到的是消息级请求，审计记录里有 CDHash

#### Scenario: 不支持的算法
- **WHEN** 系统询问扩展是否支持一种未声明的算法
- **THEN** 扩展回答不支持，并在统一日志里记下被询问的算法

#### Scenario: 记录实际使用的算法
- **WHEN** 系统让扩展执行一次签名
- **THEN** 统一日志里有一条记录，带有这次签名所用的算法和数据长度

### Requirement: 交还前校验签名
扩展 MUST 用该身份证书的公钥校验服务端返回的签名，校验不通过时向系统报告失败，不交还这个签名。

#### Scenario: 服务端返回了错误的签名
- **WHEN** 服务端返回的数据不能用该身份证书的公钥验证通过
- **THEN** 扩展向系统报告签名失败，并在日志里记下「签名校验失败」

### Requirement: 一次构建复用连接
扩展 SHALL 在同一个扩展进程内复用到服务端的连接，使连续的签名请求不必各自重新建立连接。

#### Scenario: 连续签名
- **WHEN** 一次构建连续发起 200 个签名请求
- **THEN** 全部成功，到服务端新建的连接数远少于请求数

### Requirement: 登记变更后使用新的配置
构建机注销登记并重新登记之后，扩展 MUST 使用新的服务端地址、服务端公钥指纹、构建机标识和设备密钥，即使扩展进程在这期间没有重启。

#### Scenario: 换了一台服务端
- **WHEN** 构建机注销登记后登记到另一台服务端并同步，扩展进程仍是之前那个
- **THEN** 随后的签名请求发往新的服务端，并用新的设备密钥签证明

### Requirement: 失败可诊断
任何一次签名失败，扩展 SHALL 在系统统一日志里写下一条记录，包含失败类别和服务端返回的错误码或本地错误原因。失败类别 SHALL 至少区分：无法连接服务端、请求超时、服务端证书不符、认证失败、未授权、密钥不可用、请求被拒绝、密钥来源失败、签名校验失败、设备密钥不可用。日志 MUST NOT 包含设备私钥材料。

#### Scenario: 服务端不可达
- **WHEN** 服务端不可达时 `codesign` 用令牌身份签名
- **THEN** `codesign` 失败，统一日志里有一条类别为「无法连接服务端」的记录

#### Scenario: 构建机被吊销
- **WHEN** 构建机被吊销后 `codesign` 用令牌身份签名
- **THEN** `codesign` 失败，统一日志里有一条类别为「未授权」的记录，带有服务端的错误码

### Requirement: 请求有时限
扩展 SHALL 给每个签名请求设置时限。超过时限仍未得到响应时，扩展 MUST 向系统报告失败，不让 `codesign` 无限期挂起。

#### Scenario: 服务端无响应
- **WHEN** 服务端接受了连接但迟迟不响应
- **THEN** `codesign` 在时限之后失败，统一日志里有一条超时记录

### Requirement: 扩展只有最小权限
扩展 SHALL 在 App Sandbox 里运行，只声明出站网络访问，以及与宿主共享数据所需的访问权。扩展 MUST NOT 持有或接触 Developer ID 私钥。

#### Scenario: 权限清单
- **WHEN** 检查打包好的扩展的 entitlements
- **THEN** 其中只有 App Sandbox、出站网络，以及与宿主共享数据所需的条目
