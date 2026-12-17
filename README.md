<h1 align="center">🧭 DevPilot</h1>

<p align="center">
  <strong>Ask questions about a GitHub repository. Follow the answer back to the code.</strong>
</p>

<p align="center">
  <a href="backend/pom.xml"><img alt="Java 21" src="https://img.shields.io/badge/Java_21-C2410C?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white"></a>
  <a href="backend/src/main/java/devPilot/backend/"><img alt="Spring Boot 4" src="https://img.shields.io/badge/Spring_Boot_4-287A44?style=for-the-badge&amp;logo=springboot&amp;logoColor=white"></a>
  <a href="client/package.json"><img alt="Next.js 16" src="https://img.shields.io/badge/Next.js_16-1E293B?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=white"></a>
  <a href="docker-compose.yml"><img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL_16-336791?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white"></a>
  <a href="backend/src/main/java/devPilot/backend/services/ai/"><img alt="Spring AI" src="https://img.shields.io/badge/Spring_AI-0F766E?style=for-the-badge&amp;logo=spring&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#what-it-does">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#explore-the-code">Explore the code</a> ·
  <a href="#security">Security</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#feedback">Feedback</a>
</p>

DevPilot is a **retrieval-augmented generation (RAG)** assistant for codebases. Sign in with GitHub, choose a repository and ask questions like *“Where do we validate the token?”* or *“What happens when I click Index?”*

I built DevPilot to explore the backend work behind a code assistant, from running background jobs and protecting access tokens to streaming answers and finding the right code.

## What it does

- 📂 **Indexes repositories in the background.** DevPilot fetches files through the GitHub API, so you can get started without cloning the project.
- 🔎 **Searches the selected repository.** Each question retrieves code from the repository you're exploring.
- 💬 **Streams answers as they’re written.** You can read the reply as it arrives and reopen saved chats later.
- 🔗 **Links to source files.** Open the cited files on GitHub to check the explanation against the code.

## How it works

```mermaid
flowchart LR
    files["GitHub files"] -->|Split and embed| db[("pgvector")]
    question["Your question"] -->|Search| db
    db -->|Code snippets| model["OpenAI"]
    question --> model
    model -->|Stream| chat["Chat"]
    db -->|File paths| chat

    classDef source fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef store fill:#D1FAE5,stroke:#059669,color:#065F46
    classDef ai fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef result fill:#FEF3C7,stroke:#D97706,color:#78350F
    class files,question source
    class db store
    class model ai
    class chat result
```

**During indexing**, DevPilot splits eligible files into chunks and uses OpenAI to turn each chunk into a vector. PostgreSQL stores the vectors alongside the file paths. A pgvector HNSW index speeds up similarity searches.

**When you ask a question**, DevPilot retrieves up to eight matching chunks from the selected repository. It sends the question and those snippets to the chat model, then streams the response to your browser using server-sent events.

## Explore the code

Expand a question to see how DevPilot handles it.

<details open>
<summary><strong>🟢 What stops a chat from starting before indexing finishes?</strong></summary>

[ChatView](client/components/chat/chat-view.tsx) waits for the repository to reach `READY` before showing the chat box. [ChatService](backend/src/main/java/devPilot/backend/services/ChatService.java) checks the same status when you create a session and again when you send a message. That second check matters if someone starts reindexing while a chat is open.

</details>

<details>
<summary><strong>🟠 What happens when I click Index?</strong></summary>

[RepoController](backend/src/main/java/devPilot/backend/controllers/RepoController.java) checks ownership through the indexing service, schedules the job and returns `202 Accepted`. [IndexingService](backend/src/main/java/devPilot/backend/services/indexing/IndexingService.java) reads the default branch, filters files, stores vectors in batches and saves progress. The [repository hooks](client/hooks/use-repos.ts) poll for updates.

</details>

<details>
<summary><strong>🟣 Where do the citations come from?</strong></summary>

[CodeContextRetriever](backend/src/main/java/devPilot/backend/services/ai/CodeContextRetriever.java) collects file metadata from the search results. [CitationMapper](backend/src/main/java/devPilot/backend/services/ai/CitationMapper.java) turns that metadata into citations, and [CitationChips](client/components/chat/citation-chips.tsx) builds the GitHub links.

</details>

## Security

- GitHub OAuth 2.0 handles sign-in. The backend encrypts access tokens before storing them.
- The API checks repository and chat session ownership against the signed-in user.

> [!IMPORTANT]
> Indexing sends code chunks to OpenAI for embedding. Chat sends your question and the retrieved snippets. Check that you have permission to share the code before indexing a private repository.

## Tech stack

| Layer | Technologies |
| --- | --- |
| [Frontend](client/) | Next.js, React, TypeScript, Tailwind CSS, TanStack Query |
| [Backend](backend/) | Java 21, Spring Boot, Spring Security, Spring Data JPA |
| [Search and chat](backend/src/main/java/devPilot/backend/services/ai/) | Spring AI, OpenAI embeddings and chat models |
| [Storage](docker-compose.yml) | PostgreSQL, pgvector, Docker Compose |

## What I'd do next

- [ ] Reindex only files that changed.
- [ ] Track line ranges in citations and test them against the original files.
- [ ] Try reranking search results on larger repositories.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/sushant-777/DevPilot/issues/new) or [browse existing issues](https://github.com/sushant-777/DevPilot/issues).
