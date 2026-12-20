# PDF Expert Patcher

当前工具版本 **1.4.4**（以 `VERSION` 为准）。移动标签关闭按钮、隐藏编辑侧栏关闭按钮及 AI/翻译入口，并保留现有登录持久化修复。

已知兼容基线：官网 DMG 版 PDF Expert 3.13.4 build 1177、Intel。需要 Python 3 和 Xcode / Command Line Tools。

保存文档并退出 PDF Expert，在 Terminal 执行：

```sh
cd "/Users/RaffeYang/Code/Patcher/PDF Expert Clean Patcher"
./patch.sh
```

状态检查：`./patch.sh --check`。官方更新后重新运行全量安装。

只更新指定模块时：

```sh
./patch.sh --update ToolbarPatch
```

模块名：`TabPatch`、`SidebarPatch`、`ToolbarPatch`、`KeychainFix`。未注入或官方更新清除了注入时，使用全量安装。

- 工具不保存本地备份；恢复官方状态请重新安装官方应用。
- 签名失败或目录不可写时先处理报错，不要盲目用 sudo 重跑全部流程。
- Apple Silicon 只构建过，未确认实际运行；签名变化可能影响系统权限/账号功能。

维护说明见 [AGENTS.md](AGENTS.md)；详细资料见 [docs/index.md](docs/index.md)。

排查标签布局时，可直接启动并临时禁用 TabPatch：

```sh
TABPATCH_DISABLE=1 "/Applications/PDF Expert.app/Contents/MacOS/PDF Expert"
```

先正常退出已有实例；变量存在即禁用（包括值为 `0`），取消设置后恢复。此开关保留原始 layout 调用。
