# 🧠 DeepAgents — AI Agent with `deepagents` Library

A minimal notebook demonstrating how to build a tool-equipped AI agent using the **`deepagents`** library with Google Gemini 2.5 Flash as the backbone model.

---

## 📋 Overview

This notebook shows how to create a functional AI agent in just a few lines using `deepagents` — a high-level wrapper around LangGraph and LangChain. The example agent is equipped with a `get_weather` tool and answers user queries by invoking it when needed.

---

## 🏗️ Architecture

```
User Message → DeepAgent → [get_weather tool if needed] → Gemini 2.5 Flash → Response
```

---

## 📦 Requirements

```bash
pip install -U langchain
pip install -U langchain-google-genai
pip install -qU deepagents langchain-google-genai
```

---

## 🔑 Setup (Google Colab)

Go to **Secrets** and add:

| Secret Name | Value |
|---|---|
| `GEMINI_API_KEY` | Your Google Gemini API key |

---

## 🚀 Usage

Run all cells. The agent is invoked with a sample message:

```python
response = agent.invoke({
    "messages": [{"role": "user", "content": "What is the weather in San Francisco?"}]
})
print(response["messages"][-1].content)
```

**Output:** `It's always sunny in San Francisco!` *(from the simulated tool)*

---

## 🛠️ Key Components

| Component | Description |
|---|---|
| `create_deep_agent()` | High-level agent factory from `deepagents` |
| `get_weather()` | Custom tool function — returns simulated weather |
| `gemini-2.5-flash` | Underlying LLM via `google_genai` provider |
| `system_prompt` | Sets the agent's persona as a helpful assistant |

---

## 📌 Notes

- `deepagents` abstracts the LangGraph `StateGraph` boilerplate — ideal for quickly prototyping agents.
- The `get_weather` tool is a stub returning hardcoded output. Replace with a real weather API (e.g., OpenWeatherMap) for production use.
- Unlike other notebooks in this project, DeepAgents does **not** use `InMemorySaver` — there is no persistent memory between invocations.
- To add more tools, simply define additional functions and pass them in the `tools=[]` list.
