# GitHub Pages — Privacy Policy 部署说明

## 1. 上传文件

将本目录中的 `privacy-policy.html` 上传到你的 GitHub 仓库（可单独建仓库，例如 `wuguiprivacy`）。

## 2. 启用 GitHub Pages

1. 打开仓库 **Settings → Pages**
2. **Source** 选择 `Deploy from a branch`
3. **Branch** 选 `main`，文件夹选 `/ (root)` 或 `/docs`（若 HTML 在 `docs/` 子目录则选 `/docs`）
4. 保存后等待几分钟，页面地址形如：
   - 根目录：`https://<用户名>.github.io/<仓库名>/privacy-policy.html`
   - docs 文件夹：`https://<用户名>.github.io/<仓库名>/privacy-policy.html`（若文件在 docs 根且 Pages 指向 docs）

## 3. 填入 Google Play

**Play 控制台 → 应用内容 → 隐私政策**，粘贴上述公开 URL。

## 4. 同步游戏内链接

在 Unity 中修改 `Assets/Scripts/Core/WuGuiPrivacyPolicyLinks.cs` 里的 `PrivacyPolicyUrl` 为同一 URL。  
设置弹窗中的 **Privacy Policy** 按钮会通过 `Application.OpenURL` 打开该链接。
