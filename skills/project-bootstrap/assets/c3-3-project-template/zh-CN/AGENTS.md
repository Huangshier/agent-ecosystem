# AGENTS.md

此文件是项目行为入口。

- canonical durable asset 只有 Work、Context、Procedure、Spec。
- 项目本地 Skills 是独立的晋升表面，不是第五种 canonical asset。
- packaged runtime 只拥有 manifest 管理的已安装内容；项目 workspace 文件始终属于项目本地。
- 已知入口直接使用；按需发现资产或核对工作区，不把它们设为常规任务前置。
- `check` 和 `status` 严格只读；`discover` 仅可能刷新 `.agents/.cache/catalog.json`，不会修改正式资产。修改正式资产使用明确的 authoring 操作。
