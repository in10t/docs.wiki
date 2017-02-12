<img src="http://in10t.org/images/in10t.png" width="250">
# Basic Concepts

The in10t framework is a Cloud-based auto-response service, allowing you to build intents for chat-bots.

## Concepts

**Account**

Your in10t account allows you to create and develop multiple chat-bot 'personas', each one carrying a conversation with multiple users.

**Persona**

Each persona is a collection of intent structures which describe conversational flow

**Intent**

Each intent is a conversational exchange, from simple _"Hello"_ -> _"Hello again"_ to a complex contextual flow

a simple intent:
```
	{"tag": "farewell",
         "patterns": [
		"Goodbye",
		"Talk to you later",
		"Bye",
		"Goodnight"
	    ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"Have a great day",
		"Talk again soon",
		"Goodbye for now"
			]
              }
            ]
          }
```

