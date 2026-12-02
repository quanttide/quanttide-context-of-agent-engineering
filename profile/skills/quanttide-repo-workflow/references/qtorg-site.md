# qtorg 站点参考（已退役，2026-12）

`domains/quanttide-org/apps/qtorg/src/site` 已退役：站点页面、组件与数据整体迁入 `domains/quanttide-org/apps/qtcloud-org/src/lite`，`org.quanttide.com`（OSS `qtorg-site` + CDN + DNS）已下线，qtorg 仓归档（`quanttide-archive/qtorg`）。

**现在的组织中心公开展示端**：`qtcloud-org/src/lite`——站名「量潮组织云 Lite」，含手机端适配（≤ 640px 断点）

- 形态：React + Vite + TypeScript + react-router-dom，`src/lite` 内自足；`npm run build`（tsc -b && vite build）、`npm run lint`、`npm test`（vitest + Testing Library）
- 路由：`/`（首页）、`/orgs`（组织列表）、`/orgs/{qtalliance,qttech,qtacademy,qtinstitute}`（组织页）、`/people`、`/people/:personId`（人物详情）；旧路由 `/qttech` 等 `<Navigate>` 到 `/orgs/...`
- 数据：`src/data/people.ts` 唯一数据源（`Person = { id 拼音slug, name, primary, titles[{org,title,desc?}], order, academic? }`，`OrgId = qtalliance|qttech|qtacademy|qtinstitute`）——人事变更改这一处，组织页人物区块按 `titles` 过滤自动渲染；组织结构/部门/职级仍是各组织页 TSX 内联数据，手动同步
- 发布：`lite/*` tag → `.github/workflows/deploy-lite.yml`（npm ci + build + ossutil cp）→ OSS 桶 `qtcloud-org-lite`（index.html + 404.html 单页回退）→ CDN `lite.org.cloud.quanttide.com`；版本条目在 `src/lite/CHANGELOG.md`，`package.json` version 同步 bump
- 部署验证：`curl -sI https://lite.org.cloud.quanttide.com` 取 200；`curl -s https://lite.org.cloud.quanttide.com/ | grep -o 'index-[^"]*\.js'` 对新 hash，再 grep 该 JS 里的新内容关键词

## 仍然有效的旧站教训

- **已部署 tag 绝不删重打**（2026-08-29 被用户拦截）——覆盖线上版本历史是破坏性操作；上线后又有改动就追加新版本号。发布相关任何 tag 删除/强推前必须显式确认
- **TSX 相对路径层级**：`src/pages/<org>/index.tsx`（子目录）用 `../../components`、`../../data/...`；`src/pages/Xxx.tsx`（pages 直下）用 `../components`
- **幻影 TS 错误**：修复 import 后 TS2307/TS7006 仍报 = tsbuildinfo 缓存陈旧，`rm -f node_modules/.tmp/*.tsbuildinfo && npx tsc -b --force`
- **批量正则改 TSX**：匹配模式不带闭合边界会留孤儿残块，改完必须 `npx tsc -b --force` 全量验证再提交
- **本地 SPA 深链验证**：`vite preview` 必须后台跑（前台 `&` 会被工具拒），再 curl 各路由
