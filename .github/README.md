# Page Template Designer · 页面骨架探索

从一份 PRD 出发，探索用户如何在多个页面间完成任务。适合现有模板覆盖不到的新场景，供设计师在详细设计前比较页面结构和操作路径。

[阅读设计对话记录](../备用/conversation.md)，了解为什么要单独探索页面骨架、如何离线借鉴交互模式，以及如何划分 L1、L2 和 L3 的设计范围。

## 先看示例

[模拟 PRD](../page-template-designer/examples/收货复核-模拟PRD.md) 里，收货员要连续核对多张单据，还要分辨名称末尾才有区别的商品。核对时，门店清单该不该一直留在屏幕上？

下载或克隆仓库，用浏览器打开 [收货复核评审页](../page-template-designer/examples/收货复核-骨架评审.html)。切换「保留清单」和「专注核对」，试着核对第二行、返回检查、提交并选择下一张单。两种方案用同一批数据，方便比较查找相邻单号和阅读长商品名的代价。

## 在 Codex 中使用

[下载仓库 ZIP](https://github.com/borgil370/page-template-designer/archive/refs/heads/main.zip) 后，只需把解压目录内的 [page-template-designer](../page-template-designer/) 文件夹复制到本地技能目录。安装后应能找到 `~/.agents/skills/page-template-designer/SKILL.md`。同级的 `备用/` 文件夹只存放聊天记录，无需安装。

在 macOS 或 Linux 上，也可用 Git 获取仓库并复制 Skill。

```sh
git clone https://github.com/borgil370/page-template-designer.git
mkdir -p "$HOME/.agents/skills"
cp -R page-template-designer/page-template-designer "$HOME/.agents/skills/"
```

设计参考随包提供，评审页可离线打开，无需安装前端依赖。生成方案仍需可用的 AI 运行环境。

在新对话中附上 PRD，可同时提供本地设计规范、已有模板或页面截图。例如：

> 用 $page-template-designer 阅读这份 PRD，先梳理核心工作流和可复用页面，再为有争议的部分探索不同方案。把业务依据、关键假设和取舍放在线框图旁边，等我确认后再生成 Template.md。

## 评审与交付

- **L2 任务与交互**是探索重点。在当前业务能力内比较页面拆分、操作路径和上下文保留方式。
- **L1 空间布局**落实区域主次、比例、滚动和窄屏行为。评审稿是可独立打开的 HTML 文件。
- **L3 产品建议**仅供讨论，单独成文，不进入候选方案、推荐依据或最终骨架。
- 设计师明确确认后，输出 `Template.md` 交给后续页面设计流程。

可查阅[探索方法](../page-template-designer/references/explore.md)、[离线交互模式库](../page-template-designer/references/patterns.md)和[交付约定](../page-template-designer/references/delivery.md)。
