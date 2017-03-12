<img src="http://in10t.org/images/in10t.png" width="250">
# Demo: Island Moped Rentals chat-bot

**Step-by-step creation of a chat-bot to talk w/customers of moped rental service.**

Estimated time to complete: 30mins

The conversational patterns in this example will show:
* working with intents: stateless and stateful
* use of contextual information in responses
* debugging intents

***

### Step 1 Create a new persona

(note: use your access_token and account name)
```
curl -i http://in10t.org/create -X POST -d '{"persona":"IMR", "access_token":"your_token", "account":"foo"}' -H "Content-Type: application/json"
```

`{
  "status": "persona successfully created"
}
`

***

### Step 2 Download intents files

It's useful to see the list of default intents files from our persona create step above. To do this we use the **/download** endpoint with a **"file":"?"** parameter.

```
curl -i http://in10t.org/download -X POST -d '{"file":"?", "access_token":"your_token", "account":"foo", "persona":"IMR"}' -H "Content-Type: application/json"
```
we can now see a list of files created for the new persona:

`{
  "files": [
    "intents_questions.json", 
    "intents.json", 
    "intents_onramp.json"
  ]
}
`
* intents_onramp.json
intents (if any) needed to onramp a new users conversing with this persona

* intents.json
default conversational intents for a new persona

* intents_questions.json
default conversational questions

You can download any of these files with the **/download** endpoint
```
curl -i http://in10t.org/download -X POST -d '{"file":"intents.json", "access_token":"your_token", "account":"foo", "persona":"IMR"}' -H "Content-Type: application/json" > intents.json
```

After removing the response header info we have our main intents file. Have a look through it to understand the default intents.

***
Let's try to talk to our new bot persona using our Python [convenience function](https://github.com/in10t/docs/wiki/Services). Be sure to set the correct header information (eg. the new persona name: 'IMR').

```
$ python
Python 3.5.2 (default, Sep 10 2016, 08:21:44) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from callBot import *
>>> callBot("hi", '1234')
{'response': "What is your full name?", 'response_type': 0}
>>> callBot("Jim Bean", '1234')
{'response': "Thanks for that information", 'response_type': 0}
```
and play with some of the default intents...

```
>>> callBot("what is your name?", '1234')
{'response': 'My name is IMR, Jim', 'response_type': 0}
>>> callBot("what can you do for us?", '1234')
{'response': "I'm figuring that out", 'response_type': 0}
>>> callBot("where are you?", '1234')
{'response': 'I am in the cloud', 'response_type': 0}
>>> callBot("what is a moped?", '1234')
{'response': 'moped is a motorbike that can be pedaled or driven by a low-powered gasoline engine, Was this helpful regarding moped?', 'response_type': 0}
>>> callBot("yes", '1234')
{'response': 'thank you for letting me know', 'response_type': 0}
>>> callBot("are you real?", '1234')
{'response': 'I have a big heart', 'response_type': 0}
```
The 'moped' definition is a dictionary lookup, you could have asked for any number of word definitions.

As you can see, we should provide a more suitable response to the 'what can you do...?' pattern. All of these are defined in our intents.json structure.

Let's improve one of the intents in the intents.json structure, as follows:
```
        {"tag": "IMR_what",
         "patterns": [
		"What can you do",
		"What do you do",
		"how can you help",
		"What can you do for us",
		"What good are you"
		],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"I can help you with Island Moped Rentals",
		"I help people rent mopeds",
		"I'm here to help with moped rentals"
		]
              }
            ]
          },
```
then we upload the file...

```
$ curl -i http://in10t.org/upload -X POST -F name=intents.json -F access_token="your_token" -F account=foo -F persona=IMR -F files=@intents.json

{
  "status": "upload successful to ../Bot/MyAccount/IMR/intents.json : updating synapses"
}

```
the neural-network will rebuild itself with our new intent patterns, it has to rebuild the entire network for this persona. Usually takes under a minute for a relatively new persona.

```
>>> callBot("what can you do?", '1234')
{'response': 'I help people rent mopeds', 'response_type': 0}
>>> callBot("how can you help us anyway?", "7816408832", debug=True)
{'debug': ["intent: ('IMR_what', 0.90411509803267109)",
 'response': 'I help people rent mopeds',
 'response_type': 1}
```
Notice the 2nd response_type of 1, because the pattern was a probabilistic match (not exact), debug=True shows you the probability to the IMR_what intent: 0.904 (relatively high).

