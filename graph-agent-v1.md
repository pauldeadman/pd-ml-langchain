# Microsoft Graph Agent

## High Level Design

The following is the high level design of the python project. 
With a Ollama REST API input/output which allows an LLM to be selected as part of the prompt data.
A range of LLMs can be used, the design shows the LLMs currently tested, with addition LLMs easy to integrate using LangChain's common API kit.
The Microsoft Graph API has hundred's of function calls and application has a tool library which allows additional function calls to be added which change to the core LangChain workflow.

![HLD](Images-graph-agent/HLD-Graph-Agent.png)

## Examples of operation

1. [Multi LLM Support](graph-agent-v1-llm.md)
2. [Azure Entra](graph-agent-v1-entra.md)
3. [M365 Email](graph-agent-v1-m365.md)
4. [Error Handling](graph-agent-v1-errors.md)
5. [ToDo with Delegate Acesss](graph-agent-v1-delegate-todo.md)


