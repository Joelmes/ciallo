# Ciallo Releases

This repository hosts packaged Ciallo release binaries for macOS.

No Ciallo source code is stored here. GitHub adds automatic Source code (zip/tar.gz) links to every release; those archives contain only this README.

## 首次打开 / First Launch

从 GitHub 下载 DMG 后首次打开，可能提示「无法验证开发者」或「Apple 无法验证此 App 是否包含恶意软件」。任选一种方式打开：

1. 右键点击 `Ciallo.app` →「打开」→「仍要打开」。
2. 打开「系统设置 → 隐私与安全性」，在安全性区域点「仍要打开」。
3. 终端执行（只清 quarantine，不要用 `xattr -cr`）：

```bash
xattr -dr com.apple.quarantine /Applications/Ciallo.app
open /Applications/Ciallo.app
```

`xattr -cr` 会递归清掉 App 内部所有扩展属性，可能破坏签名校验和自动更新，不要使用。

首次使用还需要在「系统设置 → 隐私与安全性 → 辅助功能」中授权 Ciallo；未授权时仍可复制到剪贴板，只是不能自动粘贴。
