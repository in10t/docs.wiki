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

