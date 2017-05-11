<img src="http://in10t.org/images/in10t.png" width="250">

### Anatomy of an Intent

Each intent is a json structure within an intents file within a persona. 

The directory structure for each account is as follows:

* **[account]**
* ___ **[persona]**
* ______ intent file: intents.json
* ______ intent file: intents_foo.json
* ______ data
* _________ user_**[userID]**.json

The file 'intents_foo.json' is created to handle intents within a conversational flow called 'foo'

An intents json structure is as follows:

```
{"intents": [
    {"tag": "ask_name",
        "patterns": [ "What's your name", "What is your name", "How do I refer to you", "Who are you" ],
         "responses": [
            {"order": 0,
             "condition": "not element_in('name','user')",
             "asks": [ "What is your full name?" ],
             "variable": "user_name",
             "type": "text",
             "actions": [
                "element_set('user', 'name', @session.user_name) if check_fullname(@session.user_name)",
                "element_set('user', 'first_name', first_word(@session.user_name) ) if check_fullname(@session.user_name)"
			]
            }
            {"order": 10,
             "condition": "element_in('first_name','user')",
             "replies": [ "My name is Intuit, [@user.first_name]", "please call me Intuit" ]
            }
         ]
    }
  ]
}
```

Let's dissect this:

Each intents file begins with the 'intents' top-level structure:

`{"intents": [ `

Each intents can have one or more tags (a list [] of tags), each tag is the label for a single intent.

`    {"tag": "ask_name",`

Each tag can have multiple patterns, each pattern is representative of the input sentence for the tag.

`        "patterns": [ "What's your name", "What is your name", "How do I refer to you", "Who are you" ], `

Each tag can have one or more responses (a list [] of responses).

`         "responses": [ `

Each response has the following elements:

An order in which to process each response.

`            {"order": 0,`

A condition for the response being carried out.

`             "condition": "not element_in('name','user')",`

Each response _may_ also have the following:

A reply:

`             "replies": [ "My name is Intuit, [@user.first_name]", "please call me Intuit" ] `

One or more actions (a list [] of actions):

`             "actions": ["element_set('user', 'name', @session.user_name)"] `

An ask (a list [] of questions for the ask):

`             "asks": [ "What is your full name?" ],`

And each ask can have options such as the question type, its choices, and the session variable to set.
