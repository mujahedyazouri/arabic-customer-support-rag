# Arabic / English Support Assistant (RAG)

`🧩 Solution blueprint — available as a custom build`

A support assistant that answers from your manuals, policies and FAQs, cites where the answer came from, and says "I don't know" instead of inventing.

## The problem

Generic chatbots make things up. Support needs answers grounded in your own documents, in the customer's language.

## What it does

- Answers only from your documents
- Shows the source of every answer
- Arabic and English
- Escalates when the answer isn't in the documents
- Easy to update: add a document, done

## How it works

![Architecture](architecture.svg)

1. Your documents are collected.
2. They are indexed for search.
3. A customer asks a question.
4. The most relevant passages are retrieved.
5. The answer is written from them, with sources.
6. If nothing relevant is found, it escalates.

## Stack

`Vector database` · `LLM API` · `n8n` · `Website widget / WhatsApp`


---

## Want this for your business?

I build this kind of system end to end: design, build, testing, handover and support. Every build is customised to your tools, your language (Arabic / English) and your process.

| | |
|---|---|
| 🌐 Website & AI assistant | [mujahedyazouri.com](https://mujahedyazouri.com) |
| 🟢 Fiverr | [fiverr.com/mujahedyazouri](https://www.fiverr.com/mujahedyazouri) |
| 🟩 Upwork | [Hire me on Upwork](https://www.upwork.com/freelancers/~01900f72b7b37ce03d) |
| 🟠 خمسات | [khamsat.com/user/mujahedyazouri](https://khamsat.com/user/mujahedyazouri) |
| 🔵 مستقل | [mostaql.com/u/mujahedyazouri](https://mostaql.com/u/mujahedyazouri) |
| 💼 LinkedIn | [in/mujahed-yazouri](https://www.linkedin.com/in/mujahed-yazouri) |
| ✉️ Email | contact@mujahedyazouri.com |

> This repository is a **showcase**. The production workflows, prompts, credentials handling and client-specific logic are not published.
