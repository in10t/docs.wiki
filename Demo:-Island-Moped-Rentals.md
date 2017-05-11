<img src="http://in10t.org/images/in10t.png" width="250">

# Demo: Island Moped Rentals chat-bot

**Step-by-step creation of a chat-bot to talk w/customers of moped rental service.**

Estimated time to complete: 30mins

The conversational patterns in this example will show:
* working with intents: stateless and stateful
* use of contextual information in responses
* intent chaining
* debugging intents
* recalculating intent synapses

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
  "status": "upload successful to ../Bot/foo/IMR/intents.json : updating synapses"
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
Notice the 2nd response_type of 1, because the pattern was a probabilistic match (not exact), debug=True shows you the probability to the IMR_what intent: 0.904 (relatively high). In this way the in10t framework classifies an input sentence with one of your specified intent structures.

***
### Step 3 Handle our moped rental common questions

We will now structure the intents we want to handle common questions. Create the file intents_mopeds.json as per below.

### intents_mopeds.json

```
{"intents": [
	{"tag": "business_hours",
         "patterns": [
		"What times are you open",
		"What are your hours",
		"When are you open"
	    ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"We are open 9am-6pm 7-days a week",
		"We are open every day from 9am to 6pm",
		"9 in the morning 'til 6 in the afternoon, every day"
			]
              }
            ]
          },
	{"tag": "payment_options",
         "patterns": [
		"Do you take credit cards",
		"What are your payment options",
		"Can I pay with a card"
	    ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"We accept most major credit cards",
		"Most major credit cards are accepted, no personal checks please",
		"VISA, Mastercard, most major credit cards accepted"
			]
              }
            ]
          },

	{"tag": "moped_questions",
         "patterns": [
		"Which mopeds do you have",
		"What types of mopeds can I rent",
		"Do you also have motorcycles",
		"Which brands of mopeds do you offer"
		],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"We can get into that, let me ask a few questions first",
		"If I may ask a few questions first",
		"We have several options, but let me understand some things first"
			],
             "note": "we refer to the intent to work through a rental",
             "actions": [ "refer_intent('I'd like to rent a moped')" ]
              }
            ]
        },

	{"tag": "moped_rental",
         "patterns": [
		"I'd like to rent a moped",
		"How can I rent a moped on the island",
		"Can we rent a bike today",
		"We would like to rent a moped this weekend"
		],

         "responses": [ 
            {"order": 10,
             "condition": "True",
             "asks": [
		"When are you looking to rent?", 
		"What's your desired rental timeframe?"
		     ],
             "variable": "ask_timeframe",
             "values": "today,tomorrow,this weekend,next week,don't know yet"
              },
            {"order": 20,
             "note": "handle same-day reservations",
             "condition": "@session.ask_timeframe == 'today'",
             "replies": [ "Please call the office at 1-800-ISMOPED to make same-day reservation",
                          "Please call us at 1-800-ISMOPED to make reservation for today, thanks" ]
              },
            {"order": 30,
             "condition": "@session.ask_timeframe != 'today'",
             "asks": [
		"How many moped operators in your group?", 
		"How many in your group will be driving mopeds?"
		     ],
             "variable": "ask_renters",
             "values": "just me, 2, 3, more"
              },
            {"order": 40,
             "condition": "@session.ask_timeframe != 'today'",
             "asks": [
		"Does everyone renting have experience with mopeds or motorcycles?", 
		"Does whoever is renting have prior moped or motorcycle experience?"
		     ],
             "variable": "ask_experience",
             "values": "yes,no"
              },
           {"order": 50,
             "note": "handle no experience",
             "condition": "@session.experience == 'no'",
             "replies": [ "Please watch this video to learn the basics: https://www.youtube.com/watch?v=5guouIjrJmM",
                          "We suggest watching this video to prepare: https://www.youtube.com/watch?v=5guouIjrJmM" ]
              },
           {"order": 100,
             "note": "jump to selection intent",
             "condition": "@session.ask_timeframe != 'today'",
             "actions": [ "refer_intent('I know which moped I want')" ]
              }
            ]
          },

	{"tag": "moped_selection",
         "patterns": [
		"I know which moped I want",
		"I want to choose the moped",
		"I am ready to select my moped"
		],
         "responses": [
           { "order": 10,
             "condition": "True",
             "replies": [ "We offer scooters from Vespa, Piaggio, Yamaha and Suzuki",
                          "We have available scooters by Vespa, Piaggio, Yamaha and Suzuki" ]
           },
           { "order": 20,
                "asks": [
	       	   "Which type of moped would you like to rent?", 
		   "Please select a moped to rent"
		        ],
                "variable": "ask_brand",
                "values": "vespa,piaggio,yamaha,suzuki"
           }
          ]
        }
    ]
}
```
and upload the new intents file
```
curl -i http://in10t.org/upload -X POST -F name=intents_mopeds.json -F access_token="your_token" -F account=foo -F persona=IMR -F files=@intents_mopeds.json

{
  "status": "upload successful to ../Bot/foo/IMR/intents.json : updating synapses"
}
```
you can check on the status of synapse recalculations, which take place when you add/edit an intent pattern. This process usually takes 1-2minues, depending on the number of patterns for all of your intents.
```
curl -i http://in10t.org/status -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"IMR"}' -H "Content-Type: application/json"

{
  "status": [
    "recalcing synapses for foo_IMR_1234"
  ]
}
```
Let's talk to our IMR chat-bot to see how it responds. We'll deliberately use language different from our intents.
```
callBot("hi, I'm wondering if you take cards?", "1234")
{'response': 'We accept most major credit cards', 'response_type': 1}
callBot("so what hours of operation do you run?", "1234")
{'response': 'We are open 9am-6pm 7-days a week', 'response_type': 1}

callBot("do you happen to have motorcycles also?", "1234")
{'response': 'We can get into that, let me ask a few questions first', 'response_type': 0}
```
In the last question we expect the 'let me ask a few questions first' to refer us to another intent to gather info, but this didn't happen (there were no additional questions). So let's try the same with debug=True
```
callBot("do you happen to have motorcycles also?", "1234", debug=True)
{'response': 'We can get into that, let me ask a few questions first', 'response_type': 0}
{'debug': ["intent: ('moped_questions', 0.99643961573216133)",
  '0: condition: True',
  "Error in action: refer_intent('I'd like to rent a moped')",
  'Error: invalid syntax (<unknown>, line 1)'],
 'response': 'We can get into that, let me ask a few questions first',
 'response_type': 0}
```
We can see that the framework attempted to process our action in order 0 "refer_intent('I'd like to rent a moped')", but clearly we have a problem with multiple embedded single-quotes (look carefully). 

This needs to be changed to:
```
"refer_intent(\"I'd like to rent a moped\")" 
```
using _backslash+doublequote_ to escape the double-quote within the quotes.

Make this change to intents_mopeds.json and upload it again.

```
callBot("do you happen to have motorcycles also?", "1234", debug=False)
{'response': 'We have several options, but let me understand some things first, When are you looking to rent?',
 'response_type': 0,
 'values': ['today',
  'tomorrow',
  'this weekend',
  'next week',
  "don't know yet"]}
```
Notice that for this intent (multiple-choice question) you get back the valid choices. This is important for front-end messaging platforms such as FB Messenger. We'll return to this in a bit.

You can see that by answering **today** we get the correct response
```
callBot("today", "1234", debug=False)
{'reply': 'Please call the office at 1-800-ISMOPED to make same-day reservation',
 'response_type': 0}
```

The rest of the conversation flows as expected
```
callBot("tomorrow", "1234", debug=False)
{'ask': 'How many in your group will be driving mopeds?',
 'response_type': 0,
 'values': ['just me', '2', '3', 'more']}
callBot("just me", "1234", debug=False)
{'ask': 'Does whoever is renting have prior moped or motorcycle experience?',
 'response_type': 0,
 'values': ['yes', 'no']}
callBot("yes I do", "1234", debug=True)
{'debug': ["intent: ('moped_rental', 1.0)",
  "50: condition: @session.experience == 'no'",
  "100: condition: @session.ask_timeframe != 'today'",
  "100: actions response: refer_intent('I know which moped I want')"],
 'response': 'We offer scooters from Vespa, Piaggio, Yamaha and Suzuki, Please select a moped to rent',
 'response_type': 0,
 'values': ['vespa', 'piaggio', 'yamaha', 'suzuki']
```

Notice in the last call (debug=True) we get referred to the intent to select a scooter. This is an example of **intent chaining**, individual intents can stand-alone and also be referred to by others.

