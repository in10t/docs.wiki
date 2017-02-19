<img src="http://in10t.org/images/in10t.png" width="250">
# Demo: Help customers with pending orders

**Step-by-step creation of a chat-bot to help customers check on pending orders.**

The conversational patterns in this example will show:
* working with intents structures
* use of contextual information in responses
* intent chaining
* external service calls

### Step 1 Create a new persona

(note: use your access_token and account name)
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo"}' http://in10t.org/create
```

`{
  "status": "persona successfully created"
}
`

### Step 2 Download intents files

It's useful to see the list of default intents files from our persona create step above. To do this we use the /download endpoint with a "file":"?" parameter.

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo", "file":"?"}' http://in10t.org/download
```
we can now see a list of files created for the new persona:
`{
  "files": [
    "intents_questions.json", 
    "intents.json", 
    "onramp.json"
  ]
}
`
* onramp.json - intents (if any) needed to onramp a new users conversing with this persona
* intents.json - default conversational intents for a new persona
* intents_questions.json - default conversational questions

You can download any of these files with the /download endpoint
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo", "file":"onramp.json"}' http://in10t.org/download > onramp.json
```

After removing the response header info we have our onramp structure for this persona. The on-ramp structure provides a set of steps for the pattern 'take my basic information', which is called by the system with each new user.

For now, let's assume that the on-ramp asks for the user's first/last name, this will be satisfied with an intent within intents_questions structure, satisfying the pattern 'this is my name'.

```
{"intents": [

        {"tag": "user_onramp",
         "patterns": [
		"take my basic information",
                "take my info"
		],
         "responses": [
           {"order": 10,
             "condition": "not element_in('name','user')",
	     "actions": [ "refer_intent('this is my name')" ]
              },
            {"order": 90,
             "condition": "element_in('name','user')",
             "replies": [ "Thank you for that information",
                          "Appreciate that info, thanks"
                        ]
              }
            ]
          }
    ]
}
```

You can download the default intents structure as follows:
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo", "file":"intents.json"}' http://in10t.org/download > intents.json
```

We want to create a new intents file with its own structure to handle the customer checking on pending orders. Simply create a new file called 'intents_orders.json' on your system, we will upload it once it's ready.

### Step 3 Create a new intent file to converse about orders

Let's start with a simple reply to typical conversational patterns for checking on an order.

**intents_orders.json**
```
{"intents": [
        {"tag": "check_orders",
         "patterns": [
		"What's the status of my order",
                "Want to check on my orders",
		"Can I get an update on my orders"
	 ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"Sure thing",
		"Let me look into that for you",
		"Happy to help"
		]
            }
         ]
        }
    ]
}
```

We use the /upload endpoint to upload this to our account/persona. Notice the slightly different parameter structure as this is a multi-part POST with a file.
```
curl -i -X POST -F name=intents_orders.json -F access_token="your_token" -F account=foo -F persona=Demo -F files=@intents_orders.json http://in10t.org/upload
```

`{
  "status": "upload successful to ../Bot/MyAccount/one/intents_orders.json : updating synapses"
}`

Notice the status **updating synapses**, the system will rebuild the neural-network for intent classification given any new intent patterns.

Our new file is now on our list:

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo", "file":"?"}' http://in10t.org/download
```

`{
  "files": [
    "intents_questions.json", 
    "intents_orders.json", 
    "intents.json", 
    "onramp.json"
  ]
}`

So now we can call the bot with a new userID, this would be an ID from your system, perhaps a cell #, an account # or some other unique value:

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"foo", "userID":"1234",  "msg":"hello"}' http://0.0.0.0:5000/call

HTTP/1.0 201 CREATED
Content-Type: application/json
Content-Length: 73
Server: Werkzeug/0.11.11 Python/3.5.2
Date: Sun, 19 Feb 2017 18:04:03 GMT

{
  "response": "What is your full name?", 
  "response_type": 0
}
```

Notice that the default on-ramp is insisting on acquiring the user's full name, so let's provide that.

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"foo", "userID":"1234",  "msg":"Jim Bean"}' http://0.0.0.0:5000/call
```

We can now ask about our orders:

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"foo", "userID":"1234", "msg":"Checking status of my order?"}' http://0.0.0.0:5000/call
HTTP/1.0 201 CREATED
Content-Type: application/json
Content-Length: 78
Server: Werkzeug/0.11.11 Python/3.5.2
Date: Sun, 19 Feb 2017 20:48:33 GMT

{
  "response": "Sure thing, happy to check on that", 
  "response_type": 0
}
```

You can add a debug parameter to see more information about intent processing. The **probability** of the sentence "What's up with my order?" for the new intent and the **condition** for its response are displayed in the debug list.

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"4417ace428", "account":"MyAccount", "persona":"one", "userID":"1234", "msg":"What'\''s up with my order?", "debug":""}' http://0.0.0.0:5000/call
HTTP/1.0 201 CREATED
Content-Type: application/json
Content-Length: 171
Server: Werkzeug/0.11.11 Python/3.5.2
Date: Sun, 19 Feb 2017 18:16:36 GMT

{
  "debug": [
    "intent: ('check_orders', 0.71902079955181031)", 
    "0: condition: True"
  ], 
  "response": "Let me look into that for you", 
  "response_type": 1
}

```

Something important happened while our new user on-ramped, the system gather a new piece of information: their name.
We can see this information in a file located in the /data subdirectory, as follows:

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo", "file":"?"}' http://in10t.org/download
```

`{
  "files": [
    "onramp.json", 
    "intents_orders.json", 
    "intents_questions.json", 
    "intents.json", 
    "data/user_1234.json"
  ]
}`

The data file is a JSON structure containing **element** names and date/value tuples, within each **namespace**. In this case the namespace is 'user', the elements are 'name' and 'first_name' (derived). In this way we capture longitudinal data within an unlimited number of namespaces and elements.

'{
    "first_name": [
        {
            "date": "02/19/2017",
            "value": "Jim"
        }
    ],
    "name": [
        {
            "date": "02/19/2017",
            "value": "Jim Bean"
        }
    ]
}'

Because you can upload/download these data files (same as with intent files) you have programmatic control of both the intents and the contextual data associated with them.


