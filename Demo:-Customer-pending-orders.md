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

After removing the response header info we have our onramp structure for this persona. The on-ramp structure provides a set of steps for the pattern 'take my basic information', which is called by the system with each new user. We'll modify this later to provide the on-ramp conversational experience we want for this persona.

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
curl -i -X POST -F name=intents_foo.json -F access_token="your_token" -F account=foo -F persona=Demo -F files=@intents_orders.json http://in10t.org/upload
```

`{
  "status": "upload successful to ../Bot/foo/Demo/intents_orders.json"
}`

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

