# Where do I start with AI?

![Eight steps from a first prompt to a safe agent](docs/cover.jpg)

This is a path from "I've only used a chatbot" to "I built an AI helper that does a real job, and I can prove it works". It tells you what to learn, in what order, what to build and which jobs use it.

## Start here

| You are | Your first three steps |
| --- | --- |
| **A student** | 1. [Python for AI](https://chhavi-gg.github.io/python-for-ai-step-by-step/), in your browser<br>2. One basic project from [Ten Gemini Projects](https://github.com/chhavi-gg/ten-gemini-projects)<br>3. Put your own version on GitHub |
| **Working in tech** | 1. [Agent From Scratch](https://github.com/chhavi-gg/agent-from-scratch), to see what frameworks hide<br>2. [RAG With Sources](https://github.com/chhavi-gg/rag-with-sources), on your own documents<br>3. [Agent Evals](https://github.com/chhavi-gg/agent-evals), before you show anyone |
| **Not technical** | 1. [Four small AIs](https://chhavi-gg.github.io/ai-from-scratch/) to play with, no code<br>2. [Agent Memory Lab](https://chhavi-gg.github.io/agent-memory-lab/): why AI forgets<br>3. [Prompt Injection Lab](https://chhavi-gg.github.io/prompt-injection-lab/): how AI gets tricked |

**On this page:** [What is it?](#what-is-it) · [Why care?](#why-should-i-care) · [Roadmap](#the-roadmap) · [See it](#what-does-it-look-like) · [Project ideas](#what-can-i-build) · [Jobs](#which-jobs-use-this) · [What next](#what-next)

## What is it?

A **language model** has read a huge amount of text and guesses what should come next. That's a chatbot.

An **agent** is that same model with tools and a goal. Ask a chatbot "where is my order?" and it can only talk. Give it a tool that looks up orders, and it can check, answer, and ask a person before it refunds anything.

## Why should I care?

- **Most organisations already use AI, but few use agents.** In 2025, [88% of surveyed organisations](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) used AI somewhere. Agents were still early. (Stanford AI Index, 2026)
- **It saves time where work can be checked.** Studies in the same report found gains of [14 to 15% in customer support and 26% in software development](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy). Gains were smaller in tasks that need deeper reasoning.
- **The skills are in demand.** Employers put [AI and big data among the fastest-growing skills](https://www.weforum.org/publications/the-future-of-jobs-report-2025/) to 2030. (World Economic Forum, 2025)

**The other side:** the Stanford report also says employment of software developers aged 22 to 25 has [fallen nearly 20% since 2024](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy). Knowing how to use a chatbot won't set you apart. Showing something you built and tested might.

## The roadmap

About three months at four hours a week. The times are estimates, so go at your own speed.

| Step | You learn to | Time | Cost |
| --- | --- | --- | --- |
| 0 | Read simple Python | 1 to 2 weeks | Free |
| 1 | Talk to a model from code | 1 week | Free to practise |
| 2 | Give it tools | 1 week | Free to practise |
| 3 | Write the loop | 1 week | Free to practise |
| 4 | Let it use your documents | 1 to 2 weeks | Free to practise |
| 5 | Manage its memory | 1 week | Free |
| 6 | Combine several | 1 week | Free to practise |
| 7 | Test it | 1 week | Free |
| 8 | Make it safe, then share it | 1 to 2 weeks | Free |

"Free to practise" means the project runs with example replies and no key. Using a real model needs a key from the company that makes it, and may cost money.

### 0. Read simple Python

You need to be able to read it, not be an expert.

- **Use:** [Python for AI, Step by Step](https://chhavi-gg.github.io/python-for-ai-step-by-step/). Nothing to install.
- **Build:** nothing yet
- [ ] **Ready when** you can explain what a list, a loop and a function do

### 1. Talk to a model

Send a question, get an answer, turn it into clean data.

- **Use:** [Gemini API Examples](https://github.com/chhavi-gg/gemini-api-examples), files 1 to 4
- **Build:** paste a messy message, get the date, place and people as JSON
- [ ] **Ready when** you can explain why the model forgets your last message

### 2. Give it tools

The model asks for a function. Your code runs it.

- **Use:** file 6 in the same examples, then Google's [function calling guide](https://ai.google.dev/gemini-api/docs/function-calling)
- **Build:** a helper that answers from a list only you have
- [ ] **Ready when** you can say who runs the tool, the model or your code

### 3. Write the loop

This is the moment it becomes an agent.

- **Use:** [Agent From Scratch](https://github.com/chhavi-gg/agent-from-scratch)
- **Build:** add one tool of your own
- [ ] **Ready when** it stops by itself after too many steps

### 4. Let it use your documents

Find the right passage, then answer from it.

- **Use:** [RAG With Sources](https://github.com/chhavi-gg/rag-with-sources)
- **Build:** the same for your own notes, with ten test questions
- [ ] **Ready when** it says "I can't find that" instead of guessing

### 5. Manage its memory

Long chats don't fit. Something has to go.

- **Use:** [Agent Memory Lab](https://chhavi-gg.github.io/agent-memory-lab/)
- **Build:** a chat that keeps one important fact forever
- [ ] **Ready when** you can name one weakness of summaries and one of search

### 6. Combine several

Chains, routers, reviewers and teams.

- **Use:** [Agent Patterns](https://github.com/chhavi-gg/agent-patterns)
- **Build:** a writer and a reviewer for something you write often
- [ ] **Ready when** you can explain why one agent was not enough

### 7. Test it

"It looked good when I tried it" is not a test.

- **Use:** [Agent Evals](https://github.com/chhavi-gg/agent-evals)
- **Build:** ten cases, three of them taken from real mistakes
- [ ] **Ready when** a change you thought was harmless turns a case red

### 8. Make it safe, then share it

An agent that reads strangers' text can be given orders by strangers.

- **Use:** [Prompt Injection Lab](https://chhavi-gg.github.io/prompt-injection-lab/), then the [OWASP list](https://genai.owasp.org/llm-top-10/)
- **Build:** put a person's yes before anything that can't be undone
- [ ] **Ready when** you can show it still behaves when the model is completely fooled

## What does it look like?

| Open this | What you'll see |
| --- | --- |
| [Four small AIs](https://chhavi-gg.github.io/ai-from-scratch/) | An AI guess the next word, sort spam and learn from its mistakes |
| [Agent Memory Lab](https://chhavi-gg.github.io/agent-memory-lab/) | Why an AI asks for something you already told it |
| [Prompt Injection Lab](https://chhavi-gg.github.io/prompt-injection-lab/) | How one hidden line in an invoice can trick an AI |

## What can I build?

| Level | Ideas |
| --- | --- |
| **Easy** (a weekend) | A tool that puts official letters in plain words. A flashcard maker for your notes. A message sorter for a small shop. |
| **Medium** (2 to 3 weeks) | A helper that answers from your college rulebook and shows the line it used. A receipt reader that fills a spreadsheet. A meeting-notes tool that lists who does what. |
| **Advanced** (a month or more) | A support agent that looks up orders and asks a person before refunds, with 20 test questions. A research helper that compares sources. A tool server your whole team can use. |

Need starting code? Pick **one** company and stay with it: [Gemini](https://github.com/chhavi-gg/ten-gemini-projects), [OpenAI](https://github.com/chhavi-gg/ten-openai-projects) or [Claude](https://github.com/chhavi-gg/ten-claude-projects). The ideas carry over. Then try [Ten Agent Projects](https://github.com/chhavi-gg/ten-agent-projects). When you need one small piece of code, look in [Gemini API Examples](https://github.com/chhavi-gg/gemini-api-examples).

## Which jobs use this?

| Role | What the work is | Show this |
| --- | --- | --- |
| **AI engineer** | Puts models into products: prompts, tools, documents, testing | An agent with tests and its results |
| **Software developer** | Adds AI features to an app that already exists | One feature that still works when the model fails |
| **Machine learning engineer** | Trains, runs and improves models. Needs more maths | A model you trained, and how you measured it |
| **Product manager** | Decides what AI should and shouldn't do | A one-page plan, with the risks |
| **Support or operations lead** | Sets up AI helpers and checks their answers | Before and after: time saved, mistakes found |

**Search for:** "AI engineer", "LLM engineer", "applied AI", "AI product manager", "conversational AI", for example on [LinkedIn Jobs](https://www.linkedin.com/jobs/). Read ten adverts, write down what they repeat, and learn that first. Titles and pay differ a lot between countries.

## What next?

**Free courses**

| Course | Good for |
| --- | --- |
| [Elements of AI](https://www.elementsofai.com/) (University of Helsinki, MinnaLearn) | No code at all |
| [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) (Google) | How models learn |
| [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) (Microsoft) | Written lessons with code |
| [5-Day AI Agents](https://www.kaggle.com/learn-guide/5-day-agents) (Google and Kaggle) | Hands-on notebooks |
| [Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) (Hugging Face) | Trying different frameworks |
| [Agent Development Kit](https://adk.dev/) (Google) | Moving from your own loop to a framework |

**Certificates:** [which exam suits you, and what it costs](https://github.com/chhavi-gg/cloud-ai-certifications).

**People to learn with:** [Hugging Face forum](https://discuss.huggingface.co/), [Kaggle](https://www.kaggle.com/learn), [Google developer communities](https://developers.google.com/community), [Bharat XR](https://bharatxr.co).

**Share your tools with any AI app:** [MCP Server Starter](https://github.com/chhavi-gg/mcp-server-starter). **Put it online:** [the cloud path](https://github.com/chhavi-gg/cloud-learning-path). **Build in 3D, AR and VR:** [the AR/VR path](https://github.com/chhavi-gg/xr-developer-roadmap).

Links and numbers checked on 26 December 2026.

[MIT licence](LICENSE)
