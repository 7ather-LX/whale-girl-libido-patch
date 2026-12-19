# v1.0.5 · 适配鲸鲸 4.3.1

> **18+ 成人向状态模拟。** 只给成年人自己的私聊/角色扮演使用。

## 检测结果

- 4.3.1 的 `Store.buildContext`、`createRuntime`、`createRouter` 钩子仍兼容；
- `/api/libido/state`、`/libido-patch/` 页面读取正常；
- 修正测试里“日期正好在 18–20 日时档位不同”的脆弱断言（改用 72 分，普通日与发情期都属于「快撑不住」），**7 项测试通过**。

## 更新

- 启动器换成 4.3.1 三栏版：
  - **补丁 / 图片 / 生理**；
  - 多文件、框架依赖构建，Defender 扫描无威胁。
- 安装器基础版本提示改为 4.3.1；
- README / NOTICE 中的基础软件仓库地址改为新仓库

  <https://github.com/whalegirl12/whale_girl>

## 安装

1. 先装鲸鲸 4.3.1；
2. 下载 ZIP 解压，双击 `install.cmd`；
3. 完全退出鲸鲸再打开；
4. 左侧「生理」栏 / `http://127.0.0.1:8787/libido-patch/`。

`data/whale-libido.json`、`data/whale-libido-config.json`、`config.json` 不会被覆盖。
