# Agentic AI Learning Path

![Eight steps from one prompt to a safe, tested agent](docs/cover.jpg)

Learn to build AI agents in eight steps. Each one ends with something you made, and a test of whether you're ready to go on.

You need basic Python. If that's new, start with the [official tutorial](https://docs.python.org/3/tutorial/), chapters 3 to 5.

## 1. Talk to a model

Send a question, get an answer, turn it into clean data.

- **Use:** [Gemini API Examples](https://github.com/chhavi-gg/gemini-api-examples), files 1 to 4
- **Build:** paste a messy message, get the date, place and people as JSON
- [ ] **Ready when** you can explain why the model forgets your last message

## 2. Give it tools

The model asks for a function. Your code runs it.

- **Use:** file 6 in the same examples, then Google's [function calling guide](https://ai.google.dev/gemini-api/docs/function-calling)
- **Build:** a helper that answers from a list only you have
- [ ] **Ready when** you can say who runs the tool, the model or your code

## 3. Write the loop

This is the moment it becomes an agent.

- **Use:** [Agent From Scratch](https://github.com/chhavi-gg/agent-from-scratch)
- **Build:** add one tool of your own
- [ ] **Ready when** it stops by itself after too many steps

## 4. Let it use your documents

Find the right passage, then answer from it.

- **Use:** [RAG With Sources](https://github.com/chhavi-gg/rag-with-sources)
- **Build:** the same for your own notes, with ten test questions
- [ ] **Ready when** it says "I can't find that" instead of guessing

## 5. Manage its memory

Long chats don't fit. Something has to go.

- **Use:** [Agent Memory Lab](https://chhavi-gg.github.io/agent-memory-lab/)
- **Build:** a chat that keeps one important fact forever
- [ ] **Ready when** you can name one weakness of summaries and one of search

## 6. Combine several

Chains, routers, reviewers and teams.

- **Use:** [Agent Patterns](https://github.com/chhavi-gg/agent-patterns)
- **Build:** a writer and a reviewer for something you write often
- [ ] **Ready when** you can explain why one agent was not enough

## 7. Test it

"It looked good when I tried it" is not a test.

- **Use:** [Agent Evals](https://github.com/chhavi-gg/agent-evals)
- **Build:** ten cases, three of them taken from real mistakes
- [ ] **Ready when** a change you thought was harmless turns a case red

## 8. Make it safe, then share it

An agent that reads strangers' text can be given orders by strangers.

- **Use:** [Prompt Injection Lab](https://chhavi-gg.github.io/prompt-injection-lab/), then the [OWASP list](https://genai.owasp.org/llm-top-10/)
- **Build:** put a person's yes before anything that can't be undone
- [ ] **Ready when** you can show it still behaves when the model is completely fooled

## Then connect and deploy

- Share your tools with any AI app: [MCP Server Starter](https://github.com/chhavi-gg/mcp-server-starter)
- Put it online: [Cloud Learning Path](https://github.com/chhavi-gg/cloud-learning-path)
- Get certified: [Cloud AI Certifications](https://github.com/chhavi-gg/cloud-ai-certifications)

## Free courses to go deeper

| Course | Good for |
| --- | --- |
| [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) (Microsoft) | Written lessons with code |
| [5-Day AI Agents](https://www.kaggle.com/learn-guide/5-day-agents) (Google and Kaggle) | Hands-on notebooks |
| [Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) (Hugging Face) | Trying different frameworks |
| [Agent Development Kit](https://adk.dev/) (Google) | Moving from your own loop to a framework |

Links checked on 25 December 2026.

[MIT licence](LICENSE)
