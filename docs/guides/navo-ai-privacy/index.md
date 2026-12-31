---
layout: "product"
nav_exclude: true
lang: "en"
permalink: "/guides/navo-ai-privacy/"
view: "privacy"
kind: "guide"
title: "What does Navo send to an AI provider and how can I pause it?"
short: "AI privacy"
description: "The recipient depends on your task and model. Generating a suggestion can send a request even if you never send the Telegram reply."
steps:
  - "Check each model in AI Assistant → Settings → Telegram. Summaries may include message excerpts. Look for the original text in draft previews."
  - "Switch automatic replies to manual. Pause model requests and check translation and fixed replies separately. A fixed reply needs no model."
  - "Review local records, assistant memory and any diagnostic logs you enabled. Check the provider’s retention controls separately."
question: "Does deleting a record retract an earlier request?"
tip: "No. Check the provider’s deletion options. Older configurations may reference NVIDIA or Ollama. Confirm the current destination before sending."
example: "A briefing containing messages on an auto-delete timer skips the local result cache. The provider’s retention policy still applies."
message_scope: true
published_on: "2026-12-21"
last_modified_at: "2026-12-31"
---
