Agent Lang client works by prompting LLM to generate **one AST node** at a time, with all choices given.

This is like human programming in IDE with IntelliSense and rich snippets.

This can be generalized to **any** language, mixing in tools as functions.

## Example: Generate `tool.conf`

Agent Lang can generate a `tool.conf` step by step, querying user in unspecified parts:

```
User -> Agent: Tool.conf for a function that converts description to code (returnType = Code)
Agent -> LLM: What can be a "Tool.conf for a function that converts description to code"?
A. genCode <Language> <Description>
B. randomCode <Language>
LLM -> Agent: A.
Agent -> LLM: What can be a "Tool.conf for a function that converts description to code"?
A. genCode "Rust" <Description>
B. genCode "Go" <Description>
C. genCode "C++" <Description>
D. genCode (askUser <Question>) <Description>
LLM -> Agent: D.
Agent -> LLM: What can be a "Tool.conf for a function that converts description to code"?
Please fill in `<Question??>` in "genCode (askUser <Question??>) <Description>".
LLM -> Agent: What is the language for Tool.conf?
Agent -> LLM: What can be a "Tool.conf for a function that converts description to code"?
Please fill in `<Description??>` in "genCode (askUser "What is the language for Tool.conf?") <Description??>".
LLM -> Agent: A function that converts description to code
Agent -> User: What is the language for Tool.conf?
User -> Agent: Agent.
Agent calls: genCode "Agent" "A function that converts description to code"
...
```