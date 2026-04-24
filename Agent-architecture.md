Tentative agent architecture:

<img width="705" height="607" alt="image" src="https://github.com/user-attachments/assets/1f2283e1-f269-4e6e-bfe8-478d7894e9d7" />

### Processes

- **P1**: Process taking in *Input* and *Context* and decides what to do next regarding the memory. It could be none, one or many of:
  - **Store**: store information from input.
  - **Retrieve**: retrieve information from memory.
  - **Delete**: delete information from memory (optional).
- **P2**: Process taking in information retrieved from memory and the current context. It produces a new context.
- **P3**: Produces an output from new context.

### Memory

One of:
- RAG-based
- Graph-based
- None (context only)

Notes:
- At this level of description and as far as the agent is concerned, the memory is a black box. Memory implementations may contain LLM processes, databases, etc.
- Memory receives plain text queries and outputs plain text, i.e. any embedding is done within the memory unit itself (the agent is not aware of any embedding activity / vector database, etc).
- Interface to memory may be separate function calls with needed parameters (ex: `store("X went to Spain in April")`, `retrieve("When did X go to Spain?")`). An example of how to implement agentic functions can be found in [Step 3 of this blog post](https://www.aimletc.com/creating-an-ai-agent-with-self-managing-memory/).
- Only operation *Retrieve* causes the memory unit to generate an output. This output is a Markdown file.