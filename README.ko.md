<a id="readme-top"></a>

<div align="center">

# OpenChat Ontology Wiki

**카카오 오픈채팅 형식의 대화 기록을 기사 카드, 이미지 프롬프트, 온톨로지 개체, 관계 그래프, LLM Wiki 노드로 바꾸는 HTML 한 파일짜리 작업대입니다. 모든 분석은 브라우저 안에서만 이루어집니다.**

![Static](https://img.shields.io/badge/stack-single%20HTML%20file-blue)
![Local only](https://img.shields.io/badge/data-stays%20in%20browser-brightgreen)

[English](./README.md) · **한국어**

</div>

---

## 🔄 동작 방식

```mermaid
flowchart LR
  A["대화 기록<br/>[시간] 이름: 내용"] --> B["parseMessages<br/>이름을 user-xxxxx로 해시"]
  B --> C["findEntities<br/>findTopics"]
  C --> D["buildEdges"]
  C --> E["buildArticles"]
  D --> F["관계 그래프"]
  E --> G["기사 카드<br/>이미지 프롬프트<br/>LLM Wiki 노드"]
```

- 각 줄은 `[시간] 이름: 내용` 형식이어야 합니다. 형식이 다른 줄은 건너뜁니다.
- 발화자 이름은 짧은 해시(`user-xxxxx`)로 바뀌므로 실제 닉네임은 결과에 나오지 않습니다.
- 개체와 주제는 `index.html` 안의 고정 키워드 규칙(`ENTITY_RULES`, `TOPIC_RULES`)으로 찾습니다. AI 모델을 호출하지 않습니다.

## 🚀 사용법

```bash
git clone https://github.com/Reasonofmoon/openchat-ontology-wiki.git
```

브라우저에서 `index.html`을 열고 **샘플 불러오기**를 누르거나 대화 기록을 붙여 넣은 뒤 **분석 실행**을 누르세요.

> [!TIP]
> 핵심 함수는 `window.OpenChatOntologyWiki`로 공개돼 있습니다. 브라우저 콘솔에서 `OpenChatOntologyWiki.runSelfCheck()`를 실행하면 내장 샘플로 파서를 점검합니다.

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
