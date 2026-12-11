<div align="center">

# KnowledgeFlow

**把 ChatGPT 长对话变成一张知识树。**

不用来回翻聊天，按主题找结论。

[![Version 0.4.0](https://img.shields.io/badge/version-v0.4.0-0e7490)](manifest.json)
[![Chrome extension](https://img.shields.io/badge/Chrome-extension-285781)](manifest.json)
[![MIT license](https://img.shields.io/badge/license-MIT-147d65)](LICENSE)

[下载 ZIP](https://github.com/whatoas/KnowledgeFlow/archive/refs/heads/main.zip) · [安装指南](#安装到-chrome) · [使用流程](#从对话到画布) · [反馈问题](https://github.com/whatoas/KnowledgeFlow/issues)

</div>

![KnowledgeFlow：把 ChatGPT 长对话变成一张知识树。打开知识画布，点击同步对话，点节点看详情。](docs/knowledgeflow-overview.svg)

和 ChatGPT 聊一个方案，关键结论、修改理由和待验证的问题常常散在几十轮对话里。KnowledgeFlow 是一个 Chrome 扩展：它把当前对话中可用的内容按主题整理成知识树。想看全局就打开画布，想核对细节就切回原始对话。

## 从对话到画布

<p align="center">
  <img src="docs/knowledgeflow-study-final.gif" width="360" alt="对话堆到 24 轮，卡诺图问题被淹没；同步后聊天卡片归入知识树，沿组合逻辑找到并展开答案。" />
</p>

**聊的时候可以跳着问，复习的时候顺着树看。**

*动图为操作示意，同步等待已剪辑，不代表实际耗时。*

| ① 打开知识画布 | ② 点击「同步对话」 | ③ 点节点看详情 |
| :--- | :--- | :--- |
| 在 ChatGPT 网页打开一段已有聊天，确认输入框没有草稿。 | 扩展在当前聊天中发送一条整理请求，把同一主题的内容合并成带层级的节点。 | 拖动画布或缩放看全局；打开节点读正文，也可以回到原始对话。 |

以学习数字电路为例：先按「组合逻辑」「时序逻辑」分章，再把卡诺图、编码与译码、触发器、计数器放入各自的分支。比如后来追问「卡诺图四个角为什么能圈在一起？」，再次同步后，这段解释应归入「组合逻辑 → 卡诺图化简」。这是整理目标；当前版本会重新生成知识树，不保证只刷新一个节点。

## 安装到 Chrome

**安装方式：Chrome 开发者模式手动加载。** 当前没有 Chrome 网上应用店安装入口；无需运行构建命令、部署服务或配置额外 API 密钥。

1. [下载 ZIP](https://github.com/whatoas/KnowledgeFlow/archive/refs/heads/main.zip)，解压。
2. 在 Chrome 地址栏打开 `chrome://extensions/`，开启 **开发者模式**。
3. 点击 **加载已解压的扩展程序**，选中解压后包含 `manifest.json` 和 `content.js` 的 **KnowledgeFlow-main** 文件夹，不要选 ZIP 或它的上一级。
4. 登录 ChatGPT，刷新已有网页标签并打开一段对话。页面内出现 **知识画布** 按钮，就可以开始使用。

从旧版升级时，建议先导出备份，再覆盖原扩展目录并重新加载；第四版沿用上一版的本地存储键。

## 第四版有什么变化？

- **卡片大小可调**：拖动节点右下角改变宽高，尺寸保存在本地。
- **标题更好扫读**：加粗的冷蓝色标题与正文区分，缩放后更容易找分支。

> **同步说明**：同步不需要额外 API 密钥，但会向当前 ChatGPT 会话发送一条整理请求，计入该会话的正常用量，并留在原始对话中。扩展只能整理可读取或模型可见的内容，长对话不保证覆盖全部历史；生成后请查看画布顶部的覆盖说明。画布数据保存在浏览器本地。项目仍是实验版，网页变化可能影响同步。

## 反馈与许可

遇到同步为空或布局异常，欢迎提 [Issue](https://github.com/whatoas/KnowledgeFlow/issues)。请注明扩展版本、操作步骤和错误提示，截图先遮住私密聊天内容。项目采用 [MIT 许可证](LICENSE)。
