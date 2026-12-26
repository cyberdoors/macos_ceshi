# macos_ceshi

独立测试仓库：用 GitHub Actions 的 macOS runner 下载 Rumark 最新正式版 macOS 产物并启动，验证能否正常运行与渲染，不改动 Rumark 本仓库。

- 目标仓库：`launcher-rs/rumark`
- CI：`.github/workflows/macos-smoke.yml`
- 运行方式：Actions → `macOS 冒烟测试` → Run workflow（或推送 main 自动触发）
- 截图与日志在每次运行的 Artifacts 中（`macos-smoke-evidence`）
