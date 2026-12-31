---
layout: "product"
nav_exclude: true
lang: "zh-CN"
permalink: "/zh-CN/guides/navo-ai-privacy/"
view: "privacy"
kind: "guide"
title: "Navo 的 AI 会收到哪些聊天内容，怎样停止请求？"
short: "AI 与聊天隐私"
description: "实际接收方取决于任务及所选模型。生成建议也会发起请求，即使最后没有发送 Telegram 消息。"
steps:
  - "在「AI 助手 → 设置 → Telegram」逐项查看模型。总结可能包含所选消息片段，拟稿要看预览是否引用原文。"
  - "不需要代发时切回「手动」。暂停模型请求后另查固定回复和翻译设置，固定文本不需要模型。"
  - "分别检查本机记录、助手记忆、已启用的诊断日志和外部服务的保留设置。"
question: "删掉本机记录会撤回请求吗？"
tip: "不会。检查服务商的删除选项。旧配置可能指向 NVIDIA 或 Ollama，先核对当前接收方。"
example: "含定时删除消息的简报不会写入 Navo 的结果缓存。已经交给服务商的内容仍按对方的规则处理。"
message_scope: true
published_on: "2026-12-21"
last_modified_at: "2026-12-31"
---
