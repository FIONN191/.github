# FIONN191 Shared GitHub Automation

这个仓库保存 `FIONN191` 项目共用的发布规范、工作流和新项目模板。

## 核心原则

- 网页和浏览器游戏提供可直接打开的在线版。
- 桌面软件提供由 CI 构建的 macOS / Windows 安装包。
- Chrome 扩展优先使用 Chrome Web Store；商店上线前只提供经过校验的测试包和提交包。
- README 只展示已经验证可用的按钮，不发布空安装包或失效链接。
- 不绕过 Chrome、macOS、Windows 或其他平台的安全机制。

完整规范见 [ONE_CLICK_DISTRIBUTION.md](ONE_CLICK_DISTRIBUTION.md)，发布前检查见
[RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md)。

## Reusable workflows

```yaml
jobs:
  deploy:
    uses: FIONN191/.github/.github/workflows/reusable-pages.yml@main
    with:
      artifact-path: .
```

可用工作流：

- `reusable-pages.yml`：构建并部署 GitHub Pages。
- `reusable-extension-release.yml`：校验 Manifest V3、生成 Release ZIP 与 Web Store ZIP。
- `reusable-release-checks.yml`：验证正式下载或在线使用链接。

项目仍应保留与自身技术栈相关的测试、签名和打包步骤。

