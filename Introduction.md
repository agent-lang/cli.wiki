Inspired from Agent, Tree of Thoughts and PL Theory, Agent Lang is a language for LLM interaction with many useful features.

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

If types match, tools can be composed naturally by LLM.