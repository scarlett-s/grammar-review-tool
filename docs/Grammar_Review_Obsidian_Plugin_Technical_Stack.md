# Grammar Review Obsidian Plugin - Recommended Technical Stack

## 1. Overall Architecture

采用纯客户端 Obsidian Plugin 架构。

    Obsidian Plugin
            |
            |
            ├── UI Layer
            |
            ├── Review Engine
            |
            ├── AI Service Layer
            |
            ├── Storage Layer
            |
            └── Editor Integration

插件不部署自己的后端服务器。

用户直接通过 API Key 调用：

-   OpenAI API
-   Anthropic API
-   OpenAI-compatible API

例如：

-   DeepSeek
-   其他兼容接口模型

------------------------------------------------------------------------

# 2. Core Language

## TypeScript

推荐：

    TypeScript 5+

原因：

-   Obsidian Plugin 官方生态主要使用 TypeScript
-   类型系统适合处理 AI JSON response
-   方便维护大型插件

------------------------------------------------------------------------

# 3. Build Tool

## esbuild

推荐：

    esbuild

原因：

-   Obsidian 官方插件模板默认使用
-   构建速度快
-   配置简单

不建议 Webpack，因为配置复杂，对插件项目收益较低。

------------------------------------------------------------------------

# 4. Obsidian Integration

## Obsidian Plugin API

负责：

-   Ribbon icon
-   Workspace
-   Right sidebar
-   Settings tab
-   File access

主要 API：

    Plugin
    WorkspaceLeaf
    ItemView
    MarkdownView
    Vault
    MetadataCache

------------------------------------------------------------------------

# 5. Editor Integration

## CodeMirror 6

Obsidian 编辑器基于 CodeMirror 6。

用于：

-   获取选中文本
-   获取 cursor position
-   添加错误 highlight
-   添加 suggestion highlight
-   点击标记

技术：

    Decoration.mark()
    StateField
    ViewPlugin

------------------------------------------------------------------------

# 6. UI Framework

## 第一版推荐

    Obsidian Component API
    +
    HTML/CSS

原因：

-   轻量
-   符合 Obsidian 风格
-   减少依赖

## 可选：Svelte

如果 UI 复杂，可以使用：

    Svelte

适合：

-   Review Card
-   Polish Tabs
-   Filter UI

不建议 React：

-   Obsidian 本身不是 React 应用
-   增加 bundle 体积
-   状态管理复杂

------------------------------------------------------------------------

# 7. State Management

推荐：

轻量状态管理。

例如：

    Custom Store

或者：

    Svelte Store

管理：

-   当前 review session
-   issues
-   card status
-   polish tabs

数据结构：

``` typescript
ReviewSession {
  filePath:string
  issues:Issue[]
  status:"active"
}
```

------------------------------------------------------------------------

# 8. AI Service Layer

设计统一接口：

``` typescript
interface AIProvider {

 review(text:string):Promise<ReviewResult>

 polish(
   text:string,
   style:PolishStyle
 ):Promise<string>

}
```

实现：

    AIProvider
        |
        ├── OpenAIProvider
        |
        ├── AnthropicProvider
        |
        └── CompatibleProvider

------------------------------------------------------------------------

# 9. AI SDK

## OpenAI

    openai npm package

## Anthropic

    @anthropic-ai/sdk

## OpenAI-compatible API

直接使用：

    fetch API

用于兼容：

-   DeepSeek
-   其他第三方模型

------------------------------------------------------------------------

# 10. AI Response Format

必须使用 JSON。

推荐：

    zod

进行 schema validation。

用于验证：

-   issue type
-   text range
-   replacement
-   explanation

避免 AI 返回格式错误。

------------------------------------------------------------------------

# 11. Storage

## Obsidian Plugin Data

使用：

    loadData()
    saveData()

保存：

-   API key
-   provider
-   model
-   preferences

------------------------------------------------------------------------

## Vault Markdown

用于：

用户错题集。

例如：

    AI Mistakes.md

使用 Obsidian Markdown Callout。

------------------------------------------------------------------------

# 12. Text Position Mapping

这是核心难点之一。

不要只保存：

    start index
    end index

因为 Accept 修改后文本长度会变化。

推荐保存：

``` typescript
{
beforeContext,
originalText,
afterContext
}
```

用于重新定位文本。

------------------------------------------------------------------------

# 13. Diff Library

第一版不需要。

原因：

-   Grammar Review 直接 replace
-   Polish 不显示 diff

未来如果需要：

    diff-match-patch

------------------------------------------------------------------------

# 14. Markdown Rendering

Polish panel 使用 Obsidian Markdown renderer。

支持：

-   Markdown
-   code block
-   callout

不要自行实现 Markdown parser。

------------------------------------------------------------------------

# 15. Testing

## Unit Test

推荐：

    Vitest

测试：

-   JSON parsing
-   issue mapping
-   replacement logic

## Manual Test

重点：

-   Source mode
-   Live Preview mode
-   Long document
-   Multiple issues
-   Accept all

------------------------------------------------------------------------

# 16. Project Structure

    src/

    ├── main.ts

    ├── settings/
    │   └── SettingsTab.ts

    ├── ai/
    │   ├── AIProvider.ts
    │   ├── OpenAIProvider.ts
    │   ├── AnthropicProvider.ts
    │   └── schemas.ts

    ├── review/
    │   ├── ReviewEngine.ts
    │   ├── IssueManager.ts
    │   └── TextMapper.ts

    ├── polish/
    │   ├── PolishManager.ts
    │   └── PolishView.ts

    ├── ui/
    │   ├── ReviewPanel.ts
    │   ├── ReviewCard.ts
    │   └── Tabs.ts

    ├── storage/
    │   └── MistakeStore.ts

    └── styles.css

------------------------------------------------------------------------

# 17. Development Order

## Phase 1

基础插件：

-   TypeScript
-   Obsidian API
-   Ribbon
-   Right sidebar

## Phase 2

AI：

-   API settings
-   Provider abstraction
-   JSON response

## Phase 3

Grammar Review：

-   Issue cards
-   Highlight
-   Accept
-   Ignore

## Phase 4

Polish：

-   Style selector
-   Tabs
-   Copy

## Phase 5

Advanced：

-   Mistake collection
-   Better text mapping
-   Connection line

------------------------------------------------------------------------

# Final Recommended Stack

  Area               Technology
  ------------------ ------------------------------------
  Language           TypeScript
  Build              esbuild
  Plugin Framework   Obsidian Plugin API
  Editor             CodeMirror 6
  UI                 Obsidian API + Svelte (optional)
  AI                 OpenAI SDK / Anthropic SDK / fetch
  Validation         Zod
  Storage            Obsidian Data API + Markdown
  Testing            Vitest
  Package Manager    npm / pnpm
