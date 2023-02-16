# Generative AI Assistant Distributions
Prompt-based control of the generative AI models is becoming more and more popular, as it simplifies development of dialog systems and at the same time adds a lightweight control layer on top of the the generative models. In this How-To we introduce our approach to the development of the Generative AI assistants using DeepPavlov Dream platform with the prompt-based control mechanism.

# Main Concepts
## Prompts
Prompts are used as a lightweight mechanism for controlling the behavior of the Generative AI Model. It is automatically added at the beginning of the input for a given model.

## Generative AI Model Services
**Generative AI Model Service** is a new service component designed to run locally a given Generative AI Model.

## Generative Skills
**Generative Skills** are a type of skills of the DeepPavlov Dream platform that encapsulate generative AI models also known as Large Language Models (LLMs). Currently, these skills provide you the means to control the behavior of the generative AI models using prompt engineering. 

In the future releases, these skills will be enhanced to incorporate structured representation of the episodic and working memory based on the dialog state and conversation history preserved within DeepPavlov Dream, as well as other means to enable tighter control of LLMs. In addition to that, these skills will incorporate support for calling APIs on behalf of the user. Stay tuned for updates.

## Generative AI Assistant Distributions
Generative AI Assistant Distributions are a type of AI Assistant distributions in the DeepPavlov Dream platform designed to use generative AI models to provide conversational experiences to the end-users through incorporation of the custom Generative Skills.

## Methods for Controlling Generative AI Models
In this release, two methods for controlling Generative AI Models are provided: 
* Each **Generative Skill** is controlled through the prompt unique to it. Prompt is automatically added at each conversation turn, allowing the developer to limit model's behavior to the provided prompt.
* Multiple **Generative Skills** can be used in the same **Generative AI Assistant**. DeepPavlov Dream Platform automatically calls the most relevant **Generative Skill* based on the similarity of the user's phrase to the given skill's **prompt**.
* If the user says something irrelevant to either of the known prompts, Generative AI Assistant will provide a fallback response using the Dummy Skill. 

# Generative AI Platform Components
## Code
New subfolder, ```prompts```, has been added to the ```common``` folder of the platform. To add new prompts to your **Generative AI Assistant**, add your prompts to it as the json files. 

_Note that the name of the ```prompt``` is used across the entire platform, so it should have only English alphabet characters. In case you want to add a space to the prompt, like ```SpaceX Prompt```, use **underscore**, like this: ```spacex_prompt.json```. Avoid using dashes (```-```) in the prompt's name._

## Services
### Generative AI Model Service
A new component, **Generative AI Model Service**, has been added to the platform, to abstract the method of calling Generative AI Models from the **Generative Skills**. In the current release, you can use any of the models available in the Transformers library.

For each Generative AI Model, you should add a separate entry to the ```docker-compose.override.yml``` file. 

_Multiple **Generative Skills** can use the same Generative AI Model, so only add new instances of the **Generative AI Model Service** when your **Generative Skills** need to use new generative AI models. E.g., if the only model your **Generative Skills** use is GPT-J, then you should use one **Generative AI Model Service** for all **Generative Skills**. If you use both GPT-J and BLOOM, then you should create two separate instances of the service, one for GPT-J, and one for BLOOM._

#### Configurable Parameters
To edit the configuration of each of the **Generative AI Model Services**, change the environmental variables through the ``args`` area of the given **Generative AI Model Service**'s  component in the ```docker-compose.override.yml``` file:

* ```PRETRAINED_MODEL_NAME_OR_PATH```: used to specify the name of the pre-trained Large Language Model;
* ```CONFIG_NAME```: used to specify the name of the config file of the selected pre-trained model in the Transformers library.

## Annotators
### Prompt Selector
**Prompt Selector** is designed to support automatic switching between multiple **Generative Skills**. It is a light-weight container that utilizes the **Sentence Ranker** component to automatically match user's phrase with the known prompts.

#### Configurable Parameters
To edit the configuration of the **Prompt Selector**, change the environmental variables through the ``args`` area of the ```prompt-selector``` component in the ```docker-compose.override.yml``` file.

* ```N_SENTENCES_TO_RETURN```: used to specify the number of sentences returned by **Prompt Selector**. 
* ```PROMPTS_TO_CONSIDER```: used to specify the prompts **Prompt Selector** should match user phrase with. You should place names of the ``prompts`` in a comma-delimited fashion, without spaces, like this:

```PROMPTS_TO_CONSIDER: prompt_name_1,prompt_name_2```

Each considered prompt should be placed in the `dream/common/prompts/' folder as '<prompt_name>.json`.

_Note: Ensure the consistency of your **Generative AI Assistant**: the number of the ```N_SENTENCES_TO_RETURN``` parameter should not exceed both the number of the available prompts and the number of the **Generative Skills**. Failure to ensuring this consistency will lead to the unexpected behavior like **Prompt Selector** suggesting prompts for the **Generative Skills** not included in your **Generative AI Assistant**.

## Skill Selectors
### (Generative) Skill Selector
The updated Skill Selector is designed to support **Generative AI Assistants** by automatically picking the most relevant **Generative Skill** through matching user's phrase with the known prompts.

It uses the aforementioned ```common/prompts/``` folder to find the known prompts list, and automatically creates a list of **Generative Skills** by replacing the ```prompt_name``` with the name of the selected ```prompt``` in the skill's name. For example, if there is a SpaceX Generative Skill and its prompt's name is "spacex" then **Skill Selector** will **automatically** replace 'prompt_name' with 'spacex' as follows:

``dff_{prompt_name}_prompted_skill`` --> ``dff_spacex_prompted_skill``

## Skills
### Generative Skill
**Generative Skill** is a new kind of the Skills in the DeepPavlov Dream Platform. 

In the DeepPavlov Dream platform, there are several layers of abstraction. Folders in the corresponding component folders (``annotators``, ``skills`` etc.) represent individual components. **Docker Compose** files define containers that incorporate files in the aforementioned component folders into the services that are used in the ```pipeline_conf.json``` by DeepPavlov Agent in the specified order to control the asynchronous pipeline. 

While typically each Skill in the DeepPavlov Dream AI Assistant distributions has its own folder, **Generative Skills** currently differ only by the prompts and the Generative AI models they use to generate responses. Hence, there is currently only one **Generative Skill** known as ``dff_template_prompted_skill`` stored in the ``skills`` directory of the repository.

However, while the code folder is the same, each individual **Generative Skill** has to be defined separately in the ```docker-compose.override.yml``` file (and other **Docker Compose** files of the given **Generative AI Assistant** distribution).

#### Configurable Parameters
To edit the configuration of the given **Generative Skill**, change the environmental variables through the ``args`` area of the **Generative Skill**'s entry in the ```docker-compose.override.yml``` file.

* ```PROMPT_FILE```: used to specify the name of the prompt file stored in the ```common/prompts/``` folder;
* ```GENERATIVE_SERVICE_URL```: used to specify the name of the **Generative AI Model** used by the given **Generative Skill**.

Thus, to add a new **Generative Skill** to your **Generative AI Assistant** distribution, you do not have to add new folder. Instead, you should use 


# Limitations
In addition to the limitations common for Generative AI models, this release has the following limitations:

* **Same prompt** is used during the entire dialog for each **Generative Skill**;
* If the conversation significantly deviates from the original prompt for any of the **Generative Skills**, the platform may stop invoking the associated **Generative Skills** and provide fallback responses;
* The number of the prompts provided to the Prompt Selector should correspond to the number of the **Generative Skills** you have in your **Generative AI Assistant**. If the number of the prompts is bigger than the number of the available **Generative Skills**, **Skill Selector** will automatically add **Generative Skills** for each of these prompts, even though the corresponding skills are unavailable. This may lead to the system providing fallback responses through its Dummy Skill.
* Prompt files should be named with lowercase and use underscores (``_``) to avoid breaking the system.


# Example Generative AI Assistant Distribution: Persona-Specific Generative AI Assistant


# Generative AI Assistant Distribution Architecture
In this release, one **template** distribution called "Dream Persona Prompted Distribution" is provided. It is an example of how a Generative AI Assistant can be designed, and it incorporates two skills: one Generative Skill named "DFF Dream Persona Prompted Skill" and a fallback skill named "Dummy" used when Generative Skill should not give user a response. 

You can use this distribution as a template from which you can build your own Generative AI Assistant Distribution. You can have just one Generative Skill, or you can add several Generative Skills. The DeepPavlov Dream platform has been updated to support running both single and multiple Generative Skills by introducing a new component called **Prompt Selector** and by enhancing the existing **Skill Selector** to automatically picking the most relevant Generative Skills by matching user's utterance with the prompts of the included Generative Skills.


## Dream Prompted Distribution

Dream Prompted distribution is an example of the prompt-based dialog system which contains one prompt-based skill, 
in particular, prompt is a persona description. 

Dream Prompted distribution contains the following skills:
* Dummy Skill (`dummy_skill`) is a fallback skill (also it is a part of agent container, so no separate container required)
* DFF Dream Persona Prompted Skill (`dff_dream_persona_prompted_skill`) is a skill created via DFF (Dialog Flow Framework)
which generates a response to the current dialog context taking into account the given prompt, i.g., bot's persona description.

### DFF Dream Persona Prompted Skill

The **DFF Dream Persona Prompted Skill** is a light-weight container sending requests to the generative service 
which utilizes a neural network for prompt-based generation.
DFF Dream Persona Prompted Skill accepts two main environmental variables:
  * `PROMPT_FILE`  contains a path to a JSON file containing dictionary with prompt, 
  * `GENERATIVE_SERVICE_URL` contains a URL of the generative service to be used.
  The service must utilize the same input-output format as Transformers-LM (`transformers_lm`). 
  * `N_UTTERANCES_CONTEXT` contains lengths of the considered context in terms of number of dialog utterances.

**Note!** DFF Dream Persona Prompted Skill utilizes a special universal template `skills/dff_template_prompted_skill`
which do not require creation of the new skill's directory. For your convenience, creating a new skill, 
you should utilize the same template folder but specify another prompt file, service port, and specify another container name.

### Prompt Selector

The distribution may contain **several Prompt-based skills.** Therefore, the **Prompt Selector** component is presented. 
The Prompt Selector is also a light-weight container utilizing **Sentence Ranker** component 
(its URL is given in `.env` file as `SENTENCE_RANKER_SERVICE_URL`) to select `N_SENTENCES_TO_RETURN` 
the most relevant prompts (precisely, it returns ordered list of prompt names) among the given ones. 
The `,`-joint list of the prompt names to be considered is given as an environmental variable `PROMPTS_TO_CONSIDER`.
Each considered prompt should be located as `dream/common/prompts/<prompt_name>.json`.

**Note!** In the Dream Persona Prompted Distribution we give a list of prompts to the Prompt Selector: `dream_persona,pizza` 
separated with semicolon just for the demonstration of the `PROMPTS_TO_CONSIDER`'s input format. Actually,
Dream Persona Prompted Distribution contains only one prompted skill which utilizes Dream Persona prompt.

### Skill Selector

You should not do any changes in the Skill Selector, it would call all the skills with the most relevant prompts
automatically according to the Prompt Selector.  If Prompt Selector annotations are detected in the user utterance, 
the Skill Selector turns on skills with names `dff_<prompt_name>_prompted_skill` for each prompt_name from
`N_SENTENCES_TO_RETURN` the most relevant prompts detected by Prompt Selector. 
Therefore, a prompt name can contain `'_'` but not `'-'`. 

**Note!** Pay attention that you may specify to the Prompt Selector prompt names 
even if the corresponding skills are not presented in the distribution, so if you, for example, specify 5 prompt names
while your distribution contains only 2 prompted skill, and you assign the number of returned most relevant prompts
(`N_SENTENCES_TO_RETURN`) to 3, you may face a situation when the Prompt Selector will choose all prompts for which
you do not have skills, so the response on that step will be provided by other skills presented in the distribution 
(in particular, by Dummy Skill for the current version of Dream Prompted distribution).

# How to Create a New Prompted Distribution

If one wants to create a new prompted distribution (distribution containing prompt-based skill(s)), one should:

1. Copy the `dream/assistant_dists/dream_persona_prompted` directory to `dream/assistant_dists/dream_custom_prompted`
(the name is an example!).
2. **For each prompt-based skill, one needs to**:
   1. create a `dream/common/prompts/<prompt_name>.json` files containing a prompt. 
   **Important!** `<prompt_name>` should only contain letters, numbers and underscores (`_`) but no dashes (`-`)!
   2. in `dream/assistant_dists/dream_custom_prompted/` folder in files `docker-compose.override.yml`, `dev.yml` 
   copy description of container `dream-persona` and replace strings `dream-persona` with `<prompt-name>` 
   (container names are using dashes) and 
   `dream_persona` with `<prompt_name>` (component names are using underscores). 
   If your prompt name is written as a single word 
   (for example, `spacexfaq` not `spacex_faq`), replace both `dream-persona` and `dream_persona` with your prompt name.
   3. for each new container (a new container for each new DFF skill) change the `SERVICE_PORT` 
   to an unused one.
3. Choose the generative service to be used. For that one needs to:
   1. in `dream/assistant_dists/dream_custom_prompted/` folder in files `docker-compose.override.yml`, `dev.yml` 
   replace `transformers-lm-gptj` container description to a new one. 
   In particular, one may replace in `PRETRAINED_MODEL_NAME_OR_PATH` parameter 
   a utilized Language Model (LM) `GPT-J` with another one from `Transformers` library. 
   Please change a port (`8130` for `transformers-lm-gptj`) to unused ones. 
   2. in all prompted skills' containers descriptions change `GENERATIVE_SERVICE_URL` to your generative model. 
   Take into account that the service name is constructed as `http://<container-name>:<port>/<endpoint>`. 
4. For each prompted skill, one needs to create an input state formatter. To do that, one needs to:
   1. in `dream/dp_formatters/state_formatters.py` duplicate function:
   ```python
   def dff_dream_persona_prompted_skill_formatter(dialog):
       return utils.dff_formatter(
           dialog, "dff_dream_persona_prompted_skill",
           types_utterances=["human_utterances", "bot_utterances", "utterances"]
       )
   ```
   2. replace string  `dream_persona` with `<prompt_name>` (component names are using underscores) in each duplicated function. 
5. In `dream/assistant_dists/dream_custom_prompted/pipeline_conf.json` for each prompt-based skill, one needs to:
   1. copy description of DFF Dream Persona Prompted Skill:
   ```json
            "dff_dream_persona_prompted_skill": {
                "connector": {
                    "protocol": "http",
                    "timeout": 4.5,
                    "url": "http://dff-dream-persona-prompted-skill:8134/respond"
                },
                "dialog_formatter": "state_formatters.dp_formatters:dff_dream_persona_prompted_skill_formatter",
                "response_formatter": "state_formatters.dp_formatters:skill_with_attributes_formatter_service",
                "previous_services": [
                    "skill_selectors"
                ],
                "state_manager_method": "add_hypothesis"
            },
   ```
   2. replace strings `dream-persona` with `<prompt-name>` (container names are using dashes) and 
   `dream_persona` with `<prompt_name>` (component names are using underscores). It will change the container name, 
   skill name, formatter name
   3. replace port (`8134` in the example) to the assigned one in 
   `dream/assistant_dists/dream_custom_prompted/docker-compose.override.yml`.
6. If one does not want to keep DFF Dream Persona Prompted Skill in their distribution, one should remove all mentions
of DFF Dream Persona Prompted Skill container from `yml`-configs and `pipeline_conf.json` files.

**Note!** Please, take into account that naming skill utilizing <prompt_name> according to the instruction above
is very important to provide Skill Selector automatically turn on the prompt-based skills which are returned as 
`N_SENTENCES_TO_RETURN` the most relevant prompts.



