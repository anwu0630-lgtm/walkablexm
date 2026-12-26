# 部署说明（免费路线）
- 当前：GitHub Pages 免费托管。GitHub 连接器无建仓权限（403），需用户本人一步：在 github.com/new 建公开仓库 walkablexm（不要勾 README），建好告诉 Muse 推送；推送后仓库 Settings → Pages → Source 选 main 分支根目录，免费 HTTPS 地址 https://anwu0630-lgtm.github.io/walkablexm/
- 域名 www.walkablexm.com：2026-12-26 查 RDAP 404 + DNS NXDOMAIN，未注册；.com 无免费注册（约 $11-12/年），按免费要求暂不购买。
- 将来绑定：1) 注册 walkablexm.com；2) DNS 加 CNAME www → anwu0630-lgtm.github.io，根域 A 记录指向 GitHub Pages 四个 IP（185.199.108-111.153）；3) 仓库 Pages 设置 Custom domain 填 www.walkablexm.com 并勾 Enforce HTTPS；4) 仓库根放 CNAME 文件内容 www.walkablexm.com。
- 数据署名：OpenStreetMap contributors / Overture Maps (ODbL)、Copernicus Sentinel-2、Meta/WRI，保留在页面页脚。
