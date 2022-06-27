# Overview
Distribution is a set of config files (Docker YAML files and pipeline_conf.json used by DeepPavlov Agent) and accompanying components and services that together form a multiskill AI Assistant built using the DeepPavlov Conversational AI Technology Stack. 

# Provided Distributions

We've already included six distributions: four of them are based on lightweight Deepy socialbot,
one is a full-sized Dream chatbot (based on Alexa Prize Challenge version) in English and a Dream chatbot in Russian.

### Deepy Base
Base version of Lunar assistant. 
Deepy Base contains Spelling Preprocessing annotator,
template-based Harvesters Maintenance Skill,
and AIML-based open-domain Program-y Skill based on Dialog Flow Framework. 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/deepy_base)

### Deepy Advanced
Advanced version of Lunar assistant. 
Deepy Advanced contains Spelling Preprocessing, Sentence Segmentation,
Entity Linking and Intent Catcher annotators, Harvesters Maintenance GoBot Skill for goal-oriented responses,
and AIML-based open-domain Program-y Skill based on Dialog Flow Framework. 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/deepy_adv)

### Deepy FAQ
FAQ version of Lunar assistant. 
Deepy FAQ contains Spelling Preprocessing annotator, 
template-based Frequently Asked Questions Skill,
and AIML-based open-domain Program-y Skill based on Dialog Flow Framework. 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/deepy_faq)

### Deepy GoBot
Goal-oriented version of Lunar assistant.
Deepy GoBot Base contains Spelling Preprocessing annotator,
Harvesters Maintenance GoBot Skill for goal-oriented responses,
and AIML-based open-domain Program-y Skill based on Dialog Flow Framework. 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/deepy_gobot_base)

### Dream
Full version of DeepPavlov Dream Socialbot.
This is almost the same version of the DREAM socialbot as at 
[the end of Alexa Prize Challenge 4](https://d7qzviu3xw2xc.cloudfront.net/alexa/alexaprize/docs/sgc4/MIPT-DREAM.pdf).
Some API services are replaced with trainable models.
Some services (e.g., News Annotator, Game Skill, Weather Skill) require private keys for underlying APIs,
most of them can be obtained for free.
If you want to use these services in local deployments, add your keys to the environmental variables (e.g., `./.env`).
This version of Dream Socialbot consumes a lot of resources 
because of its modular architecture and original goals (participation in Alexa Prize Challenge). 
We provide a demo of Dream Socialbot on [our website](https://demo.deeppavlov.ai). 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/dream)

### Dream
Mini version of DeepPavlov Dream Socialbot.
This is a generative-based socialbot that uses [English DialoGPT model](https://huggingface.co/microsoft/DialoGPT-medium) to generate most of the responses. It also contains intent catcher and responder components to cover special user requests.
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/dream_mini)

### Dream
Russian version of DeepPavlov Dream Socialbot. This is a generative-based socialbot that uses [Russian DialoGPT model](https://huggingface.co/Grossmend/rudialogpt3_medium_based_on_gpt2) to generate most of the responses. It also contains intent catcher and responder components to cover special user requests. 
[Link to the distribution.](https://github.com/deepmipt/dream/tree/main/assistant_dists/dream_russian)

# Building Own Distribution
To build your own distribution, you can add custom components to the "thirdparty" directory in the given folder (/annotators for annotators, /skills for skills/, etc.), add them to the `docker-compose.yml` and `agent/pipeline_conf.json`, build it with `docker-compose up --build`

# Publishing Your Distribution
If you want to share your distribution with other Deepy users, create a distribution directory in the `/assistant_dists/` subdirectory, move these config files to the just created distribution's subdirectory in the `/assistant_dists`, and then submit it to this repository using a PR.
