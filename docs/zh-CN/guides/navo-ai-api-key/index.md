---
layout: "product"
nav_exclude: true
lang: "zh-CN"
permalink: "/zh-CN/guides/navo-ai-api-key/"
view: "aikey"
kind: "guide"
title: "Navo 加了 API 密钥，为什么找不到模型？"
short: "接口与密钥"
description: "先核对供应商、接口协议和地址，再决定手填模型名还是向服务商获取列表。"
steps:
  - "在「AI 设置 → 账号与模型 → 供应商」选择预设或自定义接口。把密钥填在凭据栏，别贴进对话。"
  - "按供应商说明填写基础地址和协议。如果已知模型标识，可以直接填入。主动获取列表会联系服务商。"
  - "选中模型，在空会话发一条简短测试。只看到模型名还不能确认有调用权限。"
question: "改了地址为什么密钥框变空？"
tip: "切换服务或修改地址会清空刚才输入的凭据。确认域名后再填。停用旧密钥时也要在服务商处撤销。"
example: "同一个模型可能有展示名和接口标识。复制服务商控制台给出的标识，保留版本后缀。"
published_on: "2026-12-31"
last_modified_at: "2026-12-31"
---
