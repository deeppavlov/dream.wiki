# Overview
Skill Selector service should return a list of names for skills selected to generate a candidate response for a dialog.

For example:

`["chitchat", "hello_skill"]`

# Deloping Own Skill Selector
TBD

# Registering Own Skill Selector
Registering a new skill selector is done by adding its configuration to the `docker-compose.yml` located in the root directory, and to `pipeline_conf.json` located in the `/agent` subdirectory of the repository. After adding new skill, it should be built and run using `docker-compose -f docker-compose.yml up --build _skill_selector_name_`, followed by building and running agent by running command `docker-compose -f docker-compose.yml build agent` followed by `docker-compose -f docker-compose.yml up agent`.

You must register a skill selector before you can test it with your own copy of Deepy.

# Provided Skill Selectors
If no Skill Selector had been provided to the Agent, Deepy will automatically use Agent to call all registered skills for candidate generation.

There are currently none custom Skill Selectors provided. Checkout the [Roadmap](Roadmap) for the updates.

# Resources
* [Skill Selector](https://deeppavlov-agent.readthedocs.io/en/latest/api/services_http_api.html#skill-selector) @ ReadTheDoc