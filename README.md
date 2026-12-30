# ghostty-build

通过 GitHub Actions 从源码编译 [Ghostty](https://github.com/ghostty-org/ghostty) Linux x86_64 二进制。

- Ghostty 版本：`1.4.0`（在 `.github/workflows/build.yml` 的 `env.GHOSTTY_VERSION` 中修改）
- Zig 版本：`0.17.0`（`env.ZIG_VERSION`）
- 构建环境：`debian:forky` 容器（与 dbn1 的 Debian forky 一致）
- 构建参数：`zig build --prefix /build/out/usr -Doptimize=ReleaseFast -Dcpu=baseline`
- 产物：artifact `ghostty-linux-x86_64`（内含 `usr/bin/ghostty`、`usr/share/...`）

触发：push 到 `main` 或在 Actions 页面手动 `Run workflow`。
