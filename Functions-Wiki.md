### Request To Chat Bot

`native RequestToChatBot(const prompt[], id)`
> ### Parameters:
> * **prompt** is the input prompt from the player.
> * **id** is the associated ID of the request to ChatBot.
> ### Return Value:
> * returns 1 on success.
> * returns 0 on fail if prompt is empty.

### Set Characters Encoding

`native SetChatBotEncoding(encoding)`
> ### Parameters:
> * **encoding** is the encoding used in the pawn source code: 0 - W1252 (Windows-1252), 2 - (GB2312), 3 - W1251 (Windows-1251).
> ### Return Value:
> * returns 1 on success.
> * returns 0 on invalid encoding parameter.
> ### Remarks
> The default encoding is W1252.
> The text is internally converted to UTF-8 from the desired encoding and then reconverted back for ingame correct visualization!
> **This function must be used before setting everything else!**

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
> * **type** is the API choice for the chatbot: 0 - CHAT_GPT, 1 - GEMINI_AI, 2 - LLAMA, 3 - DOUBAO.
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