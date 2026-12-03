<a id="readme-top"></a>

<div align="center">

# OpenChat Ontology Wiki

**A single-file browser workbench that turns Kakao open chat style logs into article cards, image prompts, ontology entities, a relationship graph and LLM Wiki nodes. All analysis runs locally in the browser.**

![Static](https://img.shields.io/badge/stack-single%20HTML%20file-blue)
![Local only](https://img.shields.io/badge/data-stays%20in%20browser-brightgreen)

**English** · [한국어](./README.ko.md)

</div>

---

## 🔄 How it works

```mermaid
flowchart LR
  A["Chat log<br/>[time] name: text"] --> B["parseMessages<br/>names hashed to user-xxxxx"]
  B --> C["findEntities<br/>findTopics"]
  C --> D["buildEdges"]
  C --> E["buildArticles"]
  D --> F["Relationship graph"]
  E --> G["Article cards<br/>Image prompts<br/>LLM Wiki nodes"]
```

- Each line must look like `[time] name: message`. Other lines are skipped.
- Speaker names are replaced with a short hash (`user-xxxxx`), so real nicknames never appear in the output.
- Entities and topics come from fixed keyword rules in `index.html` (`ENTITY_RULES`, `TOPIC_RULES`). There is no AI model call.

## 🚀 Usage

```bash
git clone https://github.com/Reasonofmoon/openchat-ontology-wiki.git
```

Open `index.html` in a browser, click **샘플 불러오기** (load sample) or paste your own log, then click **분석 실행** (run analysis).

> [!TIP]
> The core is exposed as `window.OpenChatOntologyWiki`. Run `OpenChatOntologyWiki.runSelfCheck()` in the browser console to test the parser against the built-in sample.

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
