# holtwood-genomics/.github

Holtwood Genomics 的组织级配置仓库。这里的社区健康文件、Issue/PR 模板和 CI 模板，会在组织内各个仓库没有自己的同名文件时生效。

> **这个仓库必须保持 Public。** GitHub 只对公开的 `.github` 仓库应用组织级默认文件；改成私有后，这些兜底配置会全部失效。

## 内容

```text
profile/README.md          组织首页
.github/ISSUE_TEMPLATE/    默认 Issue 模板
.github/PULL_REQUEST_TEMPLATE.md
workflow-templates/        新仓库可复制的 CI 模板
governance/                组织治理文档和历史审计材料
CODE_OF_CONDUCT.md         行为准则
CONTRIBUTING.md            贡献指南
SECURITY.md                安全漏洞上报
SUPPORT.md                 支持说明
```

## 为什么 Issue 模板在 `.github/.github` 里

这不是笔误。GitHub 要求 Issue 模板必须放在仓库内的 `.github/ISSUE_TEMPLATE/`；本仓库本身又名叫 `.github`，所以路径看起来多套了一层。

其他社区健康文件没有这项限制。本仓库把 `CONTRIBUTING.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md` 和 `SUPPORT.md` 放在根目录。

## 生效规则

- 仓库自己的文件优先；没有对应文件时才使用这里的组织级默认文件。
- Issue 模板按目录整体覆盖：目标仓库一旦有自己的 `.github/ISSUE_TEMPLATE/`，这里的模板就不再生效。
- `workflow-templates/` 不会自动运行，只是创建新 workflow 时可选择的模板。

## 新仓库接入

1. 尽量在仓库内写自己的 `CONTRIBUTING.md` 和 `SECURITY.md`，说明该项目具体的构建、测试和漏洞上报方式。
2. 从 `workflow-templates/` 复制最接近的 CI 模板，再按项目实际命令调整。
3. 在仓库设置里启用 **Private vulnerability reporting**，否则 `SECURITY.md` 提到的私有上报入口不可用。

## 许可证

本仓库的模板和社区健康文件以 [CC0 1.0 Universal](LICENSE) 发布，方便复制到其他项目。

## 待办

- [ ] `CODE_OF_CONDUCT.md` 的举报渠道目前只有 GitHub 私信 @holtwood；如需要邮箱渠道，之后再补充。
