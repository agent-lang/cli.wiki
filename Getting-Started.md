## Use LLM

The only difference from interacting with a normal LLM is that you can specify the **type** of output. 

In each iteration of LLM call, LLM can only choose output from entries of specified type, making sure the output meets your expectation.

Request LLM with CLI:

```
# agent write --help
Usage: agent write <description> [type]
# agent write "A function that passes test 'test_add'" "Tested Code"
```

If you set the type to `String`, the agent will function as a normal LLM, directly generating the output.

If you leave the type blank, the agent will generate the type from the prompt and all avaliable types.

In order to generate more semantic entities (like `Code`), you need to register **tools** for it.

## Register Tools

Register a tool with CLI:

```
# agent tool add --help
Usage: agent tool add <path_to_tool.json>
# agent tool add ~/agent/coder.json
```

A typical `tool.conf` is as follows:

```
Lang -Language-
: Type
= "Rust" | "Go" | "C++"

genCode -A function to converts description to code-
: (lang -Language-: Lang) -> (desc -Description-: String) -> Code
= cmd "generate-code" lang desc
```

Here, `genCode` is a function that consumes a `Lang` (a enum of "Rust", "Go" and "C++") and a `String` description, returning a `Code`.

As pure LLM can only generate `String`, `genCode` serves as a method to form a instance of `Code`.