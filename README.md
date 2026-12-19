# 尤里玩法增量 MOD

`index.ts` 导出 `extended`，标识 `ww:yr-mechanics`，依赖 `ww:mechanics`。`simulation.json` 存放本版本的公共机制补丁。叠加时保留基础规则，再处理本包的 `patches`，最后加载需要此规则的扩展内容包。新增公共参数可在此处覆盖。只对个别单位使用的数值应写在各自内容 MOD 中。使用父级 `npm run simulate -- yr bldfeud 600` 验证。

## 构建与迁移

包名 `@ra2remake/yr-mechanics`。声明的运行和类型依赖包括 `@ra2remake/engine`、`@ra2remake/mechanics`。使用 Node.js 22 以上版本和 npm。多库工作区先在根目录执行 `npm ci` 和 `npm run build`。单独迁移时保留源码层级，将内部依赖按包名放入目标 npm workspace，先构建依赖，再在本库运行 `npm run build`。`dist` 提供 ESM，导入路径使用 `.js`。

本库有独立的 Git 历史，允许通过 npm 发布代码和规则，官方地图正文与媒体不进入发布包。迁移时核对依赖版本和本地资源，发布前检查授权及 `npm pack --dry-run` 清单。
