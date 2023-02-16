# DeepPavlov Dream Wiki
Welcome to the DeepPavlov Dream wiki. This is the DeepPavlov Dream user manual and documentation. It is a wiki (like Wikipedia), which means you can edit it, add new material, and so on. With your help we can make DeepPavlov Dream a very well documented system. Please help.

# Documentation
* [Distributions](Distributions) contains links and information about all available distributions of the Dream socialbot
* Wiki Guide - How to navigate and contribute to this wiki  (TBD)
* FAQ - Frequently asked questions about DeepPavlov Dream (TBD)
* [Reporting Bugs](https://github.com/deeppavlov/dream/issues)
* [How to Create a Custom DFF Skill](Creating-a-Custom-DFF-Skill)
* [How to Get Dialogues from the Database](How-to-Get-dialogues-from-the-Database)
* [Special Responses to Intents and FAQ](Special-Responses-to-Intents-and-FAQ)
* [How to Use Separate Components](How-to-Use-Separate-Components)
* [How to Create Generative AI Assistant Distribution](How-to-Create-Generative-AI-Assistant-Distribution)
* [Prompting for Response Generation](Prompting-for-Response-Generation)
* [Proxy Utilization](Proxy)

## Development Version (Main Branch)
### Core Technologies
* [Agent](Agent) orchestrates all components. It passes user input through the given pipeline.
* [Dialogue State](Dialogue-State) is a dictionary with the full information about the dialogue, user and bot (bot persona corresponding to the conducted dialogues with the particular user) profiles.
* [Connectors](Connectors) is a mechanism that allows integrating custom components into the Agent's pipeline.

### Customizable Components
* [Formatters](Formatters) are the functions that allow converting the input and output API of services into [Agent](https://github.com/deeppavlov/dream/wiki/Agent)'s API. These functions are written in Python.
* [Skills](Skills) are the components providing response candidates (one, zero or several) for the given context.
* [Annotators](Annotators) are the components fopr Natural Language Understanding (NLU), information extraction, requests for remote APIs.
* [Skill Selectors](SkillSelectors) are the components that choose a set of skills to be called for the current step to generate response candidates for the given context. Skill selection is used to decrease resource consumption and manage the dialogu development triggering not all the available skills. A pipeline uses one Skill Selector.
* [Candidate Annotators](Annotators) are the components for Natural Language Understanding (NLU) of response candidates.
* [Response Selectors](ResponseSelectors) are the components that compose a final system response out of available response candidates based on the dialogue context and candidates annotations. A pipeline uses one Response Selector.
* [Postprocessors](Annotators) are the components for Natural Language Understanding (NLU) of the final system response. Postprocessors are needed because the final response can be composed from several candidate responses, and therefore, the final response should be annotated again because we do not have a mechanism for merging annotations of the candidates responses.

### Resources
* [Developer's Guide](DevelopersGuide) - How to develop multiskill AI Assistants using Dream

# Project Information
* [What Is Dream?](https://github.com/deeppavlov/dream/wiki/What-Is-DeepPavlov-Dream%3F)
* [Goals](Goals)
* [Roadmap](Roadmap)
* [Distributions](Distributions)  
* [Publications](https://deeppavlov.ai/publications) - Publications @ DeepPavlov.ai

# Community
* How To Contribute is available in the [Developer's Guide](DevelopersGuide)
* [Code style](Codestyle) - How to check and fix code style when contributing (in pull requests)
* [Refactoring](Refactoring) - How to refactor DeepPavlov Dream

# Resources
* [Website](https://www.deeppavlov.ai/dream) Dream @ DeepPavlov.ai
* [DEMO with our main English SocialBot](https://dream.deeppavlov.ai) 
* [DeepPalvov Blog](https://www.medium.com/deeppavlov) @ Medium