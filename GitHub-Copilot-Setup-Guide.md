OCS Intelligence currently supports three models, but we are currently working on adding faster, intelligent models.

 - **Qwen3.8:27b** - Most intelligent, but typically overthinks. Best for difficult, time-insensitive tasks.
 - **Gemma4:26b** - Best for tool calling and agentic tasks. Faster than qwen3.8:27b. MoE.
 - **Qwen3.6:35b-a3b **- Best for general-purpose usage. Faster than Qwen3.8:27b. Best for long-horizon tasks. MoE.

Please complete the steps outlined below to use OCS models within GitHub Copilot Chat, free of charge.


First, click the plus in Copilot chat:

<img width="622" height="334" alt="image" src="https://github.com/user-attachments/assets/79dd4e96-c99b-454c-9613-7084f313efb5" />

Then, press Add Models -> Custom Endpoint:

<img width="1873" height="460" alt="image" src="https://github.com/user-attachments/assets/1b57e842-63bf-4761-b45f-47e68d391845" />

Choose any name for the provider (ocs_intelligence is fine)

__**Please request an API Key from the maintainers of OCS Intelligence**__

Paste the following to add our models, following standard JSON conventions:

```json
	{
		"name": "OCS Intelligence",
		"vendor": "customendpoint",
		"apiKey": "${input:chat.lm.secret.-3581f028}",
		"apiType": "chat-completions",
		"models": [
			{
				"id": "qwen3.8:27b",
				"name": "qwen3.8:27b",
				"url": "https://ai.opencodingsociety.com/v1",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 163840,
				"maxOutputTokens": 16384
			},
			{
				"id": "gemma4:26b",
				"name": "gemma4:26b",
				"url": "https://ai.opencodingsociety.com/v1",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 256000,
				"maxOutputTokens": 16384
			},
			{
				"id": "qwen3.6:35b-a3b",
				"name": "qwen3.6:35b-a3b",
				"url": "https://ai.opencodingsociety.com/v1",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 128000,
				"maxOutputTokens": 16000
			}
		]
	}
```


