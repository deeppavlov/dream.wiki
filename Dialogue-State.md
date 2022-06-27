# Dialogue State in DeepPavlov Dream

Dialogue state is a structured representation of the dialogue. It contains all information about user, bot and dialogue process. 

DeepPavlov [Agent](Agent) implies stateless information processing, i.g., all components do not store any information about the particular dialogues in their containers. There is an option to buffer some general knowledge that can be re-used in different dialogues. For example, News API Annotator stores all obtained from API news for some time (optional parameter) having an opportunity to utilize these news in other dialogues and not sending API requests every time.

## Dialogue State from High-level
![](https://2.downloader.disk.yandex.ru/preview/fc9e7708ed25460ac01ab0e43c17d7eb88a5d292df5d46f7c94de3c768f18653/inf/Swto7D2wQ75TeSgnkItnkGfRHKhnai98KOshdudMgKffBQt_GP5KHQFa2fmXz9rDz7SmGm459-NAscXm8wUtxg%3D%3D?uid=908385922&filename=DeepPavlovDream_0.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&owner_uid=908385922&tknv=v2&size=2478x1312)
