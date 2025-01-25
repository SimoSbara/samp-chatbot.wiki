### Request To Chat Bot

`native RequestToChatBot(const prompt[], id)`
> ### Parameters:
> * **prompt** is the input prompt from the player.
> * **id** is the associated ID of the request to ChatBot.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if prompt is empty.

### Clear Memory (Chat History)

`native ClearMemory(id)`
> ### Parameters:
> * **id** is the associated ID of the conversation of the ChatBot.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if the conversation doesn't exists.
> ### Remarks
> Each new conversation is created by sending the first prompt, the chat history is automatically updated internally.


### Select Chat Bot

`native SelectChatBot(type)`
> ### Parameters:
> * **type** is choosing which bot use: 0 - CHAT_GPT, 1 - GEMINI_AI, 2 - LLAMA.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if type is out of range.

### Set API Key

`native SetAPIKey(const apiKey[])`
> ### Parameters:
> * **apiKey** is the personal API KEY for accessing Chat Bot API.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if apiKey is empty.

### Set System Prompt

`native SetSystemPrompt(const systemPrompt[])`
> ### Parameters:
> * **systemPrompt** is the system prompt used for contextualize Chat Bot to your purpose. It can be empty for disabling system prompt.
> ### Return Value:
> * always returns 1.

### Set Model

`native SetModel(const model[])`
> ### Parameters:
> * **model** is the model string provided from API Documentation of each Chat Bot Provider.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if model is empty.