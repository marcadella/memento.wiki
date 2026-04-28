Tentative agent architecture:

<img width="705" height="607" alt="image" src="https://github.com/user-attachments/assets/544213fc-0c2c-4603-9208-7310ae61590c" />

### STM and LTM

- *Short term memory* (STM): Low-capacity, highly contextualized and highly mutable memory. Composed of:
  - *Contextual memory*: short document containing the immediate context the agent is currently being immersed in.  
Ex: I am in a discussion with my friend agent Paul about the well being of turtles. Etc... Could also include current plan.  
"Contextual memory could be saved and recalled???
  - *Flash memory*: a copy of the $k$ last tokens of the discussion.
- *Long term memory* (LTM): long-lasting and high capacity (but decontextualized) memory. Content may decay over time, but content is mostly immutable.

### Processes

- **P1**: Process taking in *Input* and *Context* and produces a *Thought process*.  
Ex: "X tells me he went to Spain in April. This is an important piece of information." 
- **P2**: Process taking in the *Thought process* and builds a list of queries to the memory:
  - **Store**: store information from input.
  - **Retrieve**: retrieve information from memory.
  - **Delete**: delete information from memory (optional).
- **P3**: Process taking in information retrieved from memory, the thought process, and the current context, and produces a new context (or context update).
- **P4**: Produces an output from new context.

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

### LLMs

Used in literature:

- [Alpaca](https://github.com/tatsu-lab/stanford_alpaca) is a fine-tuned model good at following user instructions.
Available in LM studio. 2 years old.
- text-davinci003: non-dialogue optimized LLM
- gpt-3.5-turbo
- text-embeddingada-002: text embeddings