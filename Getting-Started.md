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

## Use LLM

As shown above, the only difference from interacting with a normal LLM is that you can specify the **type** of output. 

In each LLM step, only output with your given type will be prompted, making sure the output meets your expectation.

Request LLM with CLI:

```
# agent write --help
Usage: agent write <description> <type>
# agent write "A function that passes test 'test_add'" "Tested Code"
```