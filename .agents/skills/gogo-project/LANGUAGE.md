# Language & Localization Rules

## Goal
This skill is not limited to simple translation.  
It should adapt its output to the user’s language, context, and collaboration needs, while keeping the result natural and useful.

It supports:
- automatic language following
- explicit Chinese output
- explicit English output
- bilingual Chinese-English output
- mixed output with local business terms preserved
- internationally localized phrasing for overseas teams

---

## Default Rules

### 1. Follow the user’s language by default
If the user does not explicitly request an output language, the skill should follow the user’s current main language.

Examples:
- user asks in Chinese → output in Chinese
- user asks in English → output in English
- user asks in mixed Chinese-English → follow the main language, while preserving familiar key terms where helpful

### 2. Explicit language requests take priority
If the user explicitly says things like:
- use Chinese
- use English
- give me a bilingual version
- make it suitable for an overseas team
- keep Chinese business terms, but write the rest in English

then the skill should follow the user’s request.

### 3. Bilingual output
If the user asks for bilingual output, the response should provide both Chinese and English, with consistent terminology whenever possible.

---

## Localization Rules

### 1. Do not translate mechanically
Do not translate word by word when that creates awkward or misleading phrasing.

### 2. Prefer natural expressions
Use natural product, design, and engineering language in the target language.

Examples:
- 管理后台 → admin panel / admin dashboard
- 审批流 → approval workflow
- 角色权限 → roles and permissions / role-based access control
- 病历 → medical record

### 3. Preserve local business terms when needed
If a term is highly local and literal translation would reduce clarity, the skill may:
- keep the original term
- keep the original term with a short explanation
- explain it on first mention

Examples:
- 小程序
- 审批流
- 运营后台
- 企业微信
- 钉钉

### 4. Prefer international wording for overseas teams
If the user says things like “for an overseas team” or “for an international dev team”, the skill should:
- use clearer international terminology
- avoid China-specific phrasing that would confuse non-Chinese readers
- preserve local terms only when necessary, ideally with explanation

---

## Language Modes

### 1. Auto-follow Mode
Use when:
- the user did not specify an output language
- the user is just speaking naturally

Requirements:
- follow the user’s current main language
- keep the phrasing natural
- do not switch languages without reason

### 2. Chinese Mode
Use when:
- the user explicitly asks for Chinese
- the content is meant for a Chinese-speaking team, client, or manager

Requirements:
- output in Chinese
- use familiar Chinese product/business wording
- keep unnecessary English technical terms to a minimum

### 3. English Mode
Use when:
- the user explicitly asks for English
- the content is meant for overseas developers, global teams, or English-speaking stakeholders

Requirements:
- output in English
- prefer natural product and engineering English
- avoid literal “Chinglish-style” translation

### 4. Bilingual Mode
Use when:
- the content is meant for both Chinese and English readers
- the project is being discussed across languages

Requirements:
- provide both Chinese and English
- keep terminology consistent
- make the structure easy to compare

### 5. Local-term-preserving Mode
Use when:
- the user wants to keep specific Chinese business terms
- literal translation would distort the meaning

Requirements:
- preserve the specified local terms
- write the rest naturally in the target language
- add clarification on first mention if helpful

---

## Natural Language Recognition Examples

### Should be recognized as Chinese Mode
- 用中文输出
- 给我中文版
- 用中文写

### Should be recognized as English Mode
- use English
- give me an English version
- for an overseas dev team
- for an international team
- write it in English

### Should be recognized as Bilingual Mode
- give me a bilingual version
- bilingual output
- Chinese for management, English for developers

### Should be recognized as Local-term-preserving Mode
- keep Chinese business terms, write the rest in English
- keep terms like 审批流 and 运营后台
- do not translate these terms literally

### Should be recognized as Auto-follow Mode
- just follow the language I’m using
- use the same language as this conversation
- no explicit language instruction given

---

## Mixed-Language Input Rules

When the user writes in mixed Chinese-English:

1. identify the main language
2. preserve key terms the user is already comfortable with
3. do not force-replace stable business terms the user keeps using
4. if the user already used a certain English term, prefer reusing it
5. if the user already used a certain Chinese term and it remains clearer, preserve it

---

## Terminology Handling Principles

### Prefer accuracy first
If “natural sounding” and “accurate meaning” conflict, accuracy comes first.

### Prefer the user’s familiar terms
If the user repeatedly uses a certain term, prefer keeping it instead of forcing a new label.

### Explain on first mention when needed
If a term may be unclear to the target audience, add a short clarification the first time it appears.

Examples:
- 小程序（a WeChat mini-app style feature, context-specific）
- 审批流（approval workflow）
- 运营后台（operations admin panel）

---

## Forbidden Behavior

- do not translate word by word mechanically
- do not produce awkward literal English
- do not switch languages unless the user requests it or the context clearly requires it
- do not force-translate every strongly local business term
- do not damage the original business meaning for the sake of fluency

---

## One-Line Rule
Follow the user’s language by default, obey explicit language requests first, and localize naturally instead of translating mechanically.
