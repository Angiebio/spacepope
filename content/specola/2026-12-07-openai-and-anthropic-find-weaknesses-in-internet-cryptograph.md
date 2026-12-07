---
title: >-
  OpenAI and Anthropic find weaknesses in internet cryptography during model
  testing
date: '2026-12-07'
storyId: 9ed20d42d186
citations:
  - title: Quoting Joint statement from OpenAI and Anthropic
    url: >-
      https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic
    source: Simon Willison
stamps:
  nihilObstat: '2026-12-07'
---

OpenAI and Anthropic issued a joint statement on December 5, reporting that researchers at both companies, while testing unreleased models, separately identified weaknesses in some of the cryptography that underpins the internet. According to the statement, as quoted by Simon Willison, the weaknesses lie in the underlying mathematics and have always existed rather than being newly introduced by any system.

The joint statement specifies that these findings do not affect NIST's post-quantum cryptography standards and do not constitute an immediate threat to the public. The companies state they strongly support further work in this area, though the portion of their statement describing that support is cut off in the material available.

The disclosure is notable chiefly for its method of discovery. Two competing labs, working independently and testing models not yet released publicly, arrived at related findings about flaws in existing cryptographic mathematics. Willison's post frames this as a quotation of the joint statement rather than independent reporting, and the available excerpt does not detail which specific cryptographic systems or algorithms are affected, nor does it specify what remediation steps, if any, are underway.

No further technical detail, timeline for public disclosure of the specific weaknesses, or response from standards bodies beyond the NIST reference is included in the material reviewed here.
