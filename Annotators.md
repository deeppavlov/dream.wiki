# Overview
Annotators are components (connectors/services) that annotate a given user's utterance.

An example of an annotator is NER: this annotator may return a dictionary with `tokens` and `tags` keys:

`{"tokens": ["Paris"], "tags": ["I-LOC"]}`

Another example is Sentiment Classification annotator. It can return a list of labels, e.g.:

`["neutral", "speech"]`

# Developing Own Annotator
TBD

# Registering Own Annotator
Registering a new annotator is done by adding its configuration to the `docker-compose.yml` located in the root directory, and to `pipeline_conf.json` located in the `/agent` subdirectory of the repository. After adding new annotator, it should be built and run using `docker-compose -f docker-compose.yml up --build _annotator_name_`, building and running agent by running command `docker-compose -f docker-compose.yml build agent` followed by `docker-compose -f docker-compose.yml up agent`.

You must register an annotator before you can test it with your own copy of Deepy.

# Provided Annotators
Currently, we provide two annotators for the basic distribution:

* Emotion Classification
* Spell Checking Classification

We plan to eventually ship them as part of the DeepPavlov Library and then re-add them to the Deepy distributions as native DeepPavlov Library components.

# Resources
* [Annotators](https://deeppavlov-agent.readthedocs.io/en/latest/api/services_http_api.html#annotator) @ ReadTheDocs