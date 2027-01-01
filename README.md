# 围桌 · DiceFrame 好友直连版

本项目基于 DiceFrame 前端，按 GNU AGPL v3 发布。完整许可见 LICENSE。修改日期为 2027-01-01。非 DiceFrame 官方站点。

该站点使用浏览器端的好友直连功能。自定义入口文件为 frontend-v3/index.html、table.css、table.ts、tableGuest.ts。直连会话只在当前标签页内保存，修改见 src/peer/store/peerSessionStorage.ts。入口测试位于 src/peer/game/__tests__/guestEntry.spec.ts。网页只提供玩家客户端。房主在自己的 DiceFrame 服务中开启好友直连并按席位邀请。

## 构建

从站点根路径的 source.zip 获取可编辑代码，解压到独立工作目录。原始图片以未修改的形式在同站点 v2-assets 目录提供，资产列表见 assets.json。使用 Node.js 22.16 或更新的兼容版本、npm 和 Python 3。以下命令在解压目录执行，将 ORIGIN 换成获取源码的 HTTPS 站点根地址。

```
node get_images.mjs ORIGIN
cd frontend-v3
npm ci
node node_modules/vitest/vitest.mjs run src/peer/game/__tests__/guestEntry.spec.ts
node node_modules/vite/bin/vite.js build
cd ..
python package_player.py
python make_pages.py
```

Pages 构建结果位于同级目录 diceframe-table，使用相对资源路径。也可直接将 static-shared 中下载的原图复制到 static-v3/v2-assets，把 LICENSE 和 source.zip 一起放在 static-v3。请使用独立的 HTTPS 源托管。无需在站点保存房主地址、访问令牌、API 配置、游戏数据或直连口令。

## 单文件版本

使用上述命令构建后，将 vite.guest.ts 复制到 frontend-v3，在该子目录执行

    node node_modules/vite/bin/vite.js build --config vite.guest.ts
    cd ..
    python publish_player.py

玩家版保留中文和英文，插图按需加载。所有游戏脚本与样式均内嵌于 index.html，进入房间时无需再从托管站点请求 JavaScript。网络配对与实时通信依赖浏览器和双方网络。
