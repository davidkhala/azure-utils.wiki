# Azure AI Search
formerly known as Azure Cognitive Search
- having vector
- standalone outside AI Foundry


# Microsoft Foundry
The platform of Azure AI services
- [portal](https://ai.azure.com/)
- aka. Azure AI Foundry

grouping hierarchy: Resource > Project
## Resource
- Resource name is **globally unique**
  - If the resource using the name was deleted in the last 48 hours, you may need to [purge the deleted resource](https://go.microsoft.com/fwlink/?linkid=2215493).
- Design: one resource per azure region
## Project
all project region inherit from AI Foundry

## Limit
- Models not found
  - QWEN
  - Claude
- As of Oct 2025, `Web search options` in `Chat Completion` API not supported in any models of Azure AI Foundry
  - Solution: use agent pattern with `Bing Grounding Tool`, `Azure AI Search Tool` in  tool list
  - [source](https://learn.microsoft.com/en-us/answers/questions/5566366/when-azure-openai-enables-or-changes-its-web-searc)

## Pricing
Models
- Use `GPT-4o-1120` for pricing `gpt-4o` model

[Deployment Types](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/deployment-types?view=foundry)
- there is no fixed concurrency number can be guaranteed
- 每种模型都有自己的 PTU → TPS（tokens per second）换算表。
# Azure Open AI

Deprecated notice
<img  alt="image" src="https://github.com/user-attachments/assets/61c33d01-08ff-4952-9144-b23773627d7b" />

<img  alt="image" src="https://github.com/user-attachments/assets/183bf50a-c231-470d-8fe6-fc09667ae7ef" />


# Agent tools


## Grounding
Grounding with Bing Search
- price: $35 per 1K transactions -> $0.035 per tx
