---
title: Running local LLMs inside Datasette for data analysis and custom apps
date: '2026-12-11'
storyId: 88bb3f2e1967
citations:
  - title: >-
      Running local LLMs like Qwen inside Datasette to analyze data and build
      custom apps (Advent Day 9)
    url: https://simonwillison.net/2026/Dec/9/running-local-llms
    source: Simon Willison
stamps:
  nihilObstat: '2026-12-11'
---

Simon Willison has published the ninth entry in his December Advent series, describing a new plugin called datasette-llama-server for his Datasette data-analysis tool.

The plugin runs a llama-server subprocess, drawing on the llama.cpp project, to serve local language models such as Qwen. Once running, these models can be prompted directly through Datasette, according to Willison's post.

The post links to the datasette-llama-server repository on GitHub and to the llama.cpp project, which provides the underlying server implementation. A YouTube video is also linked alongside the post, though the supplied material does not describe its contents or its relationship to the written entry.

Willison frames the work as part of his ongoing Advent series exploring local and custom tooling for data analysis. The entry positions the plugin as a way to connect Datasette, previously known primarily as a tool for publishing and exploring structured data, to locally hosted models rather than remote API services.

No benchmarks, performance claims, or capability assessments for the models in question appear in the supplied source material. The post is dated December 9, 2026, and credited solely to Willison, who maintains both Datasette and the Advent series under his own byline.
