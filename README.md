# 易传

纯前端、零后端的个人文档中转站：以独立的 GitHub 数据仓库作为文件存储，部署在 GitHub Pages 上，换设备也能在线预览和下载。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Vue 3](https://img.shields.io/badge/Vue-3-42b883)
![Vitest](https://img.shields.io/badge/Vitest-116%20passed-6E9F18)

## 功能

- **文件库**（免登录）：按类型分类、关键词搜索与排序；支持预览 TXT、MD、CSV、DOCX、PDF、XLS、XLSX，其余支持格式仅下载；下载带进度、镜像回退与本地缓存。
- **管理台**（需令牌）：仓库设置与连接测试；拖拽或选择文件顺序上传，显示真实进度，支持同名覆盖确认、失败重试与取消；删除需二次确认。
- **支持格式**：上传支持 `txt`、`md`、`doc`、`docx`、`pdf`、`xls`、`xlsx`、`ppt`、`pptx`、`csv`。

## 技术栈

- Vue 3 + Vite + Vue Router
- GitHub Contents API（文件读写）+ Vitest（单元测试）

## 本地开发与测试

```bash
pnpm install          # 安装依赖
pnpm dev              # 启动开发服务器
pnpm build            # 生产构建
pnpm preview          # 预览构建产物
pnpm test             # 运行单元测试
pnpm test:coverage    # 运行测试并生成覆盖率报告
```

测试覆盖 `src/lib/**`，语句、分支、函数、行覆盖率阈值均为 80%。当前 6 个测试文件，共 116 个用例。

> 修改测试后可在 Trae 中执行 `/sync-test-count`，自动运行测试并同步上方徽章与用例数。

## License

[MIT](LICENSE)
