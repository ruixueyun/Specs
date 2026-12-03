# RuiXue CocoaPods Specs

瑞雪 iOS SDK 的 CocoaPods 索引仓库。CocoaPods Trunk 自 2026-12-02 起只读，瑞雪 SDK 的新版本统一发布到本仓库。

## 接入方式

在 `Podfile` 顶部添加以下两个 source：

```ruby
source 'https://github.com/ruixueyun/Specs.git'
source 'https://github.com/CocoaPods/Specs.git'

pod 'RXSDK_Pure', '4.0.0.1001'
pod 'RXUIKit',    '4.0.0.1002'
```

然后执行：

```bash
pod install --repo-update
```

`https://github.com/CocoaPods/Specs.git` 用于拉取微信、Facebook 等第三方依赖，需要保留。

## 发布新版本（SDK 维护者）

首次在本机添加仓库：

```bash
pod repo add ruixueyun-specs https://github.com/ruixueyun/Specs.git
```

发布：

```bash
pod repo push ruixueyun-specs <Pod>.podspec --allow-warnings --skip-tests --skip-import-validation
```

发布前需先将 podspec 对应的 tag 推送到该 Pod 的 GitHub 仓库。
