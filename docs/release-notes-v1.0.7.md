# v1.0.7 · 适配鲸鲸 4.6.4.1

> **18+ 成人向状态模拟。** 只给成年人自己的私聊/角色扮演使用。

## 检测结果

- 当前安装目录已是 4.6.4.1（2027-01-01 官方更新），上游没有更新版本；
- 官方更新覆盖了 `server.js` 的补丁钩子和旧三栏启动器，已恢复；
- 4.6.4.1 的 `Store.buildContext`、`createRuntime`、`createRouter` 仍兼容；
- `/api/libido/state` 与 `/libido-patch/` 面板正常；
- 7 项状态测试通过。

## 更新

- 启动器换成 4.6.4.1 三栏版：**补丁 / 图片 / 生理**；
- Defender 扫描无威胁；
- 安装器基础版本提示改为 4.6.4.1；
- 升级不会覆盖 `data/whale-libido.json`、`data/whale-libido-config.json`、`config.json`。

## GitHub

- 基础软件：<https://github.com/Banan1cee/whale_girl>
- 本补丁：<https://github.com/7ather-LX/whale-girl-libido-patch>
