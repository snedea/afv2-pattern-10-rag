```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#4DD0E1','primaryTextColor':'#000','primaryBorderColor':'#0097A7','lineColor':'#757575','secondaryColor':'#ff8fab','tertiaryColor':'#7EE787'}}}%%
graph TD
    startAgentflow_0([Start])
    style startAgentflow_0 fill:#7EE787,stroke:#333,stroke-width:2px
    agentAgentflow_0[Query Analyzer]
    style agentAgentflow_0 fill:#4DD0E1,stroke:#333,stroke-width:2px
    retrieverAgentflow_0[Document Store Retriever]
    style retrieverAgentflow_0 fill:#4DD0E1,stroke:#333,stroke-width:2px
    llmAgentflow_0((Answer Generator))
    style llmAgentflow_0 fill:#64B5F6,stroke:#333,stroke-width:2px
    agentAgentflow_1[Answer Formatter]
    style agentAgentflow_1 fill:#4DD0E1,stroke:#333,stroke-width:2px
    directReply_0[Direct Reply]
    style directReply_0 fill:#FFD700,stroke:#333,stroke-width:2px

    startAgentflow_0 --> agentAgentflow_0
    agentAgentflow_0 --> retrieverAgentflow_0
    retrieverAgentflow_0 --> llmAgentflow_0
    llmAgentflow_0 --> agentAgentflow_1
    agentAgentflow_1 --> directReply_0
```

![Nodes](https://img.shields.io/badge/Nodes-6-blue) ![Agents](https://img.shields.io/badge/Agents-2-green) ![Complexity](https://img.shields.io/badge/Complexity-Moderate-yellow) ![Memory](https://img.shields.io/badge/Memory-Enabled-purple) ![Tools](https://img.shields.io/badge/Tools-0-red)

---

**Total Nodes**: 6 | 
**Agents**: 2 | 
**Complexity**: Moderate

<details>
<summary><b>🔍 View Agent Details (Click to Expand)</b></summary>

| Agent | Type | Description |
|-------|------|-------------|
| 🚀 Start | Start | Starting point of the agentflow |
| 🤖 Query Analyzer | Agent | Extract optimal search terms from user question... |
| ⬜ Document Store Retriever | Retriever | Retrieve information from document store using ... |
| 💬 Answer Generator | LLM | Generate grounded answer from retrieved context... |
| 🤖 Answer Formatter | Agent | Format JSON answer into user-friendly text with... |
| 💭 Direct Reply | DirectReply | Return formatted answer to user |

</details>


### 🎨 Node Type Legend

| Icon | Type | Description |
|------|------|-------------|
| 🚀 | Start | Entry point of the workflow |
| 🤖 | Agent | AI agent with reasoning capabilities |
| 💬 | LLM | Large Language Model node |
| 🔀 | Condition | Branching logic |
| 🎯 | ConditionAgent | AI-powered conditional routing |
| 🔧 | Tool | External tool integration |
| ▶️ | ExecuteFlow | Execute another workflow |
| ⚙️ | CustomFunction | Custom JavaScript function |
| 🌐 | HTTP | HTTP request node |
| 👤 | HumanInput | Request human input/approval |
| 💭 | DirectReply | Direct message response |
| 🔄 | Loop | Loop back to previous node |
| 🔁 | Iteration | Iterate over array |
| 📝 | StickyNote | Documentation note |
