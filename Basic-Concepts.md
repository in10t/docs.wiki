<img src="http://in10t.org/images/in10t.png" width="250">

# Basic Concepts

The in10t framework is a Cloud-based auto-response service, allowing you to build stateful intents for chat-bots.

## Concepts

**Account**

Your in10t account allows you to create and develop multiple chat-bot 'personas', each one carrying a conversation with multiple users. Each conversation is stateful and carries context.

___

**Persona**

Each persona is a collection of intent structures which describe conversational flow . When a persona is created by an account, initial json files are created in it by default: intents.json, intents_questions.json, intents_onramp.json. They are default conversational intents which you can modify and extend.

___

**Intent**

Each intent is a conversational exchange, from simple _"Hello"_ -> _"Hello again"_ to a complex contextual flow

a simple intent:
```
{"tag": "farewell",
      "patterns": [ "Goodbye", "Talk to you later", "Bye", "Goodnight" ],
      "responses": [
           {"order": 0,
            "condition": "True",
            "replies": [ "Have a great day", "Talk again soon", "Goodbye for now" ]
           }
      ]
}
```
Each intent established multiple 'patterns' and one or more 'responses'.

The *intent* is the key construct in the in10t framework. It is the central element of conversation. A conversation will span multiple intents seamlessly.

An intent can be stateless or _stateful_. A stateful intent is one that responds based on information about the user and the conversational context with that user.

___

**Pattern**

Each pattern is an example of user input associated with an intent. The in10t framework takes the patterns and builds a neural-network from which to classify input.

___

**Responses**

Each response is a step in the intent's conversational flow. 
Responses can be replies, questions, specific actions (eg. remembering information) or a referral to another intent.

### Example of replies:

```"replies": [ "Thank you for that information", "Appreciate that info, thanks" ]```

```"replies": [ "Thank you [@user.name] for that information", "Appreciate that info [@user.first_name], thanks" ]```

[More information on longitudinal data.](https://github.com/in10t/docs/wiki/Longitudinal-Data)

### Example of questions:

```"asks": [ "What is your full name?" ]```

### Example of actions: (set a variable and delete it)

```
"actions": [ "element_set('session', 'some_variable', 'foo')", 
             "element_del('session', 'some_variable')" ]
```

[See Actions documentation for more info.](https://github.com/in10t/docs/wiki/Actions)
___

**Order**

‘Order’ within an intents json structure is the sequential order for a response. An intent can have one of many responses, each response with an order and condition. In this way an intent can do multiple things _sequentially and conditionally_.

‘Order’ is the sequential order in which each response is processed i.e. a response within an intents json structure whose order has a value of 5, gets processed before a response whose order has a value of 10.

___

**Condition**

Each response has a condition that is evaluated before the response is processed, in this way the conversational flow can easily 'branch' based on information, either persisted or from the current session.

The simplest condition is: `"condition": "True"`

Conditions can check for session information, user information, entity extracted data, etc.

```"condition": [ "element_in('variable','session')" ]```

[More information on longitudinal data.](https://github.com/in10t/docs/wiki/Longitudinal-Data)

___

Each response may also [optionally] have the following:

**note**

A note about the intent or ordered step within the intent




