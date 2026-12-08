---
title: Free Software Architecture Diagrams (CC BY 4.0)
permalink: /diagrams/
description: Original Linux kernel hardening, verified boot, RAG chatbot and Laravel queue diagrams by Mpiric Software – free to reuse in blogs, slides and docs with credit.
---

# Free Software Architecture Diagrams

Original diagrams by the engineering team at [Mpiric Software](https://mpiricsoftware.com/). Use them in your blog posts, slides, course notes or internal docs – free, including commercially – as long as you give credit (see [license](#license)).

Each diagram is available as **SVG** (scalable, editable) and **PNG** (2400 × 1350).

---

## Linux Kernel Hardening – Layers

The six layers of kernel hardening, in the order you apply them: build config, boot parameters, sysctls, LSMs, verified boot and CI verification.

![Linux kernel hardening layers diagram](linux-kernel-hardening-layers.png)

[SVG](linux-kernel-hardening-layers.svg) · [PNG](linux-kernel-hardening-layers.png) · Explained in: [Linux Kernel Hardening Checklist](https://mpiricsoftware.com/linux-kernel-hardening-checklist/)

## Verified Boot Chain for Embedded Linux

Hardware root of trust → signed bootloader → signed kernel → dm-verity rootfs → IMA/EVM, plus rollback protection and an encrypted data partition.

![Verified boot chain for embedded Linux diagram](verified-boot-chain.png)

[SVG](verified-boot-chain.svg) · [PNG](verified-boot-chain.png) · Related: [Kernel security & hardening](https://mpiricsoftware.com/kernel-security-and-hardening/) · [Embedded Linux development](https://mpiricsoftware.com/custom-linux-software-development/)

## RAG Chatbot over Internal Documents – Reference Architecture

Structure-aware ingestion, hybrid retrieval with permission filtering, reranking, a score floor for "I don't know", mandatory citations and an evaluation set.

![RAG chatbot reference architecture diagram](rag-chatbot-architecture.png)

[SVG](rag-chatbot-architecture.svg) · [PNG](rag-chatbot-architecture.png) · Explained in: [RAG Chatbot: 7 Design Decisions](https://mpiricsoftware.com/rag-chatbot-architecture-checklist/) · Related: [Conversational AI & chatbot development](https://mpiricsoftware.com/conversational-ai-chatbot-development/) · [Custom LLM development](https://mpiricsoftware.com/custom-llm-development/)

## Calling LLM APIs from Laravel – Queue Pattern

Dedicated queue, `RateLimited` and `ThrottlesExceptions` job middleware, HTTP timeouts and retries, and the timeout ordering rule that prevents double processing.

![Laravel LLM queue pattern diagram](laravel-llm-queue-flow.png)

[SVG](laravel-llm-queue-flow.svg) · [PNG](laravel-llm-queue-flow.png) · Explained in: [Calling LLM APIs from Laravel](https://mpiricsoftware.com/laravel-llm-api-queue/) · Related: [Laravel development](https://mpiricsoftware.com/laravel-development-company/)

---

## License

All diagrams in this folder are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, adapt and share them for any purpose, provided you give appropriate credit and link to the license.

### How to credit

**Markdown**

```markdown
Diagram: [Mpiric Software](https://mpiricsoftware.com/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
```

**HTML**

```html
<p>Diagram: <a href="https://mpiricsoftware.com/">Mpiric Software</a>,
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></p>
```

**Slides / print:** `Diagram: Mpiric Software (mpiricsoftware.com), CC BY 4.0`

Found a mistake or want a diagram on another topic? [Open an issue](https://github.com/mpiricsoftware/mpiricsoftware/issues).
