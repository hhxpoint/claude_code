# claude_code

这是一个包含了 Claude Code (2.1.88) 相关源码和配置的仓库。

## 项目简介

**Claude Code** 是一个强大的 AI 编程辅助工具。当前仓库保留了 `2.1.88` 版本的核心源码（整理在 `CC-Source` 目录下），供研究、学习和自定义扩展使用。

## 目录结构

```text
claude-code(2_1_88)/
├── CC-Source/            # 核心源码和依赖目录
│   ├── src/              # TypeScript 源代码，包括命令、插件、API配置等
│   ├── vendor/           # 包含各种外部环境或二进制工具的源码资源
│   ├── node_modules/     # 本地 npm 依赖包
│   └── ...
```

## 环境配置

要在此基础上进行开发或运行，请确保您在本地环境中完成以下配置：

1. **依赖环境**：
   - 安装 [Node.js](https://nodejs.org/zh-cn/) (建议使用最新的 LTS 版本，如 v18 或 v20)。
   - 包管理工具建议使用 `npm` 或者 `pnpm`。

2. **环境变量与安装**：
   ```bash
   # 进入核心源码目录
   cd CC-Source
   
   # 如果需要重新安装依赖（虽然node_modules已存在部分内容，但建议根据 package.json 重新安装）
   npm install
   ```

3. **运行与编译**：
   该项目采用了 TypeScript (源码位于 `src` 目录下)，可以使用如下命令进行编译：
   ```bash



   # 具体执行命令参考项目内原本的 package.json 中的 scripts
   npm run build
   ```

## 注意事项

- **API Key**：在使用 Claude Code 进行任何实际的请求调用时，需要向环境变量中注入有效的 `ANTHROPIC_API_KEY`。
- **模块说明**：源码中涵盖了不同的运行模块，包含 CLI 工具 (`cli.js`)，核心处理工具 (`tools.ts`, `QueryEngine.ts`)，以及 VSCode 调试支持。

<!-- project-chart:start -->

## Project Composition

<a href="assets/project-composition.svg"><img src="assets/project-composition.svg" alt="File type composition of hhxpoint/claude_code" width="100%"></a>

<sub>1910 files by type · snapshot 2026-12-02</sub>
<!-- project-chart:end -->

## 许可

所有源码和配置均受原作者及公司许可协议约束，仅供个人学习或合法授权下使用。
