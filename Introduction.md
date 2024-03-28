Inspired from Agent, Tree of Thoughts and PL Theory, Agent Lang is a language for LLM interaction with useful features.

## Output validation

LLMs can make mistakes. They can call non-existent functions, imagining to have non-existent abilities, or making wrongly-typed outputs.

Using Agent Lang as a client, LLM is informed **all** valid responses for the next iteration, and forced to make decision step-by-step.

Even if LLM respond wrongly in one request, Agent Lang will validate the request, and retry with a different seed if validation did not pass.

Agent Lang is like IntelliSense, but for LLM.

## Ambiguity resolution

Human struggle to spot ambiguity in statements, so do LLMs. They make false assumptions about information not given, thus giving bad-quality outputs.

Using Agent Lang, in each iteration LLM is prompted to complain lack of information if not sure what to do, making active communication with its user.

## Composable tools

Everything is a function in Agent Lang, including information request (String -> String), code test (Code -> Tested Code), constructors and etc.

If types match, tools can be composed naturally by LLM. For example, interaction with user can happen when filling **any** String.

User can register client tools with CLI, further extending the capabilities of agent.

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