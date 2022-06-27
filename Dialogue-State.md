# Dialogue State in DeepPavlov Dream

Dialogue state is a structured representation of the dialogue. It contains all information about user, bot and dialogue process. 

DeepPavlov [Agent](Agent) implies stateless information processing, i.g., all components do not store any information about the particular dialogues in their containers. There is an option to buffer some general knowledge that can be re-used in different dialogues. For example, News API Annotator stores all obtained from API news for some time (optional parameter) having an opportunity to utilize these news in other dialogues and not sending API requests every time.

## Dialogue State from High-level
![](https://disk.yandex.ru/i/SJpxKYAdderQDg)
