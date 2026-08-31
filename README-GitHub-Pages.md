# GitHub Pages — Lucky Turtle Match（隐私政策 + app-ads.txt）

对齐已验证通过的仓库结构：`nutboltcolorsort`（`index.html` + `privacy-policy.html` + `app-ads.txt` 同目录）。

## 公开地址

| 文件 | URL |
|------|-----|
| 首页（跳转隐私政策） | https://zhanghaoaaa.github.io/xingyunwuguiduiduipeng/ |
| 隐私政策 | https://zhanghaoaaa.github.io/xingyunwuguiduiduipeng/privacy-policy.html |
| **app-ads.txt（AdMob 验证关键）** | https://zhanghaoaaa.github.io/xingyunwuguiduiduipeng/app-ads.txt |

`app-ads.txt` 内容：

```text
google.com, pub-6400547057022542, DIRECT, f08c47fec0942fa0
```

## Google Play 商店网站（务必改成项目路径）

**商店设置 → 网站** 请填：

```text
https://zhanghaoaaa.github.io/xingyunwuguiduiduipeng
```

不要只填 `https://zhanghaoaaa.github.io`。  
螺母项目能通过验证，是因为商店网站对应到带仓库名的路径，AdMob 会抓该路径下的 `app-ads.txt`。

## 部署步骤

1. 本仓库开启 **Settings → Pages**，Source：`main` / `(root)`
2. `git push` 后等待 1–5 分钟
3. 浏览器打开上面三个 URL，确认 `app-ads.txt` 为纯文本一行
4. Play 商店网站改成项目路径并保存
5. AdMob → 添加商店信息 → **检查是否更新**

## 游戏内链接

Unity：`WuGuiPrivacyPolicyLinks.PrivacyPolicyUrl` 已指向  
`https://zhanghaoaaa.github.io/xingyunwuguiduiduipeng/privacy-policy.html`
