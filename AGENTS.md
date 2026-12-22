# Adytum

Adytum 把 Apple Developer ID 签名私钥集中保管在一台 Mac 上，构建机通过 CryptoTokenKit 令牌扩展远程请求签名，私钥不分发到构建机。

项目处于设计阶段，尚无实现代码。

## 文档

- [架构设计](docs/architecture.md)：组件划分、签名流程、密钥来源接口、协议、认证。
- [CryptoTokenKit 平台约束](docs/cryptotokenkit.md)：令牌扩展的工作机制、已知的坑、各项结论的证据等级和验证状态。
- [威胁模型](docs/threat-model.md)：这个方案防什么、不防什么。
- [参考资料](docs/references.md)：同类方案和一手资料的链接。

## 约定

- 文档用简体中文，代码标识符和专有名词保持原文。
- 平台行为的结论必须标注证据等级，见 [CryptoTokenKit 平台约束](docs/cryptotokenkit.md) 开头的说明。没有实测过的行为不写成事实。
