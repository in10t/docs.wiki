<img src="http://in10t.org/images/in10t.png" width="250">

# Demo: Help customers with pending orders

**Step-by-step creation of a chat-bot to help customers check on pending orders.**

Estimated time to complete: 30mins

The conversational patterns in this example will show:
* working with intents: stateless and stateful
* use of contextual information in responses
* intent chaining
* external service calls
* debugging intents

***

### Step 1 Create a new persona

(note: use your access_token and account name)
```
curl -i http://in10t.org/create -X POST -d '{"persona":"Demo", "access_token":"your_token", "account":"foo"}' -H "Content-Type: application/json"
```

`{
  "status": "persona successfully created"
}
`

***

### Step 2 Download intents files

It's useful to see the list of default intents files from our persona create step above. To do this we use the **/download** endpoint with a **"file":"?"** parameter.

```
curl -i http://in10t.org/download -X POST -d '{"file":"?", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json"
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
curl -i http://in10t.org/download -X POST -d '{"file":"intents_onramp.json", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json" > intents_onramp.json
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
curl -i http://in10t.org/download -X POST -d '{"file":"intents.json", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json" > intents.json
```

We want to create a new intents file with its own structure to handle the customer checking on pending orders. Simply create a new file called 'intents_orders.json' on your system, we will upload it once it's ready.

***

### Step 3 Create a new intent file to converse about orders

Let's start with a simple reply to typical conversational pattern for checking on an order. We'll expand on this later.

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

We use the **/upload** endpoint to upload this to our account/persona. Notice the slightly different parameter structure as this is a multi-part POST with a file.
```
curl -i http://in10t.org/upload -X POST -F name=intents_orders.json -F access_token="your_token" -F account=foo -F persona=Demo -F files=@intents_orders.json
```

`{
  "status": "upload successful to ../Bot/MyAccount/one/intents_orders.json : updating synapses"
}`

Notice the status **updating synapses**, the system will rebuild the neural-network for intent classification given any new intent patterns.

Remember you can setup upload to happen automatically with any file-change in your working directory, see details in [services: upload](https://github.com/in10t/docs/wiki/Services).

Our new file is now on our list:

```
curl -i http://in10t.org/download -X POST -d '{"file":"?", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json"
```

`{
  "files": [
    "intents_questions.json", 
    "intents_orders.json", 
    "intents.json", 
    "intents_onramp.json"
  ]
}`

So now we can call the bot with a new userID and our **/call** endpoint, this would be an ID from your system, perhaps a cell #, an account # or some other unique value:

```
curl -i http://in10t.org/call -X POST -d '{"msg":"hello", "userID":"1234", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json"

{
  "response": "What is your full name?", 
  "response_type": 0
}
```

Notice that the default on-ramp is insisting on acquiring the user's full name, so let's provide that.

```
curl -i http://in10t.org/call -X POST -d '{"msg":"Jim Bean", "userID":"1234", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json"
```

We can now ask about our orders:

```
curl -i http://in10t.org/call -X POST -d '{"msg":"Checking status of my order?", "userID":"1234", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json" 

{
  "response": "Sure thing, happy to check on that", 
  "response_type": 0
}
```

or using our Python [convenience function](https://github.com/in10t/docs/wiki/Services):

```
from callBot import callBot
callBot("Checking status of my order?", '1234')
```

You can add a debug parameter to see more information about intent processing. The **probability** of the sentence "What's up with my order?" for the new intent and the **condition** for its response are displayed in the debug list.

```
callBot("Checking status of my order?", '1234', debug=True)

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
curl -i http://in10t.org/download -X POST -d '{"file":"?", "access_token":"your_token", "account":"foo", "persona":"Demo"}' -H "Content-Type: application/json"
```

`{
  "files": [
    "intents_onramp.json", 
    "intents_orders.json", 
    "intents_questions.json", 
    "intents.json", 
    "data/user_1234.json"
  ]
}`

The data file is a JSON structure containing **element** names and date/value tuples, within each **namespace**. In this case the namespace is 'user', the elements are 'name' and 'first_name' (derived). In this way we capture longitudinal data within an unlimited number of namespaces and elements.

```
{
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
}
```

Because you can upload/download these data files (same as with intent files) you have programmatic control of both the intents and the contextual data associated with them.

***

### Step 4 add stateless intents for common questions

Let's add to our intent_orders structure, additional intents to handle common questions. These will be simple stateless intents.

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
                "Sure thing, happy to check on that",
                "Let me look into that for you right now",
                "Happy to help you with that"
		]
            }
         ]
        },

        {"tag": "check_hours",
         "patterns": [
                "When are you open",
                "What are your hours",
                "What times can I come there"
	 ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"We're open MON-FRI 9am-6pm, WEEKENDS noon-6pm"
		]
            }
         ]
        },
        {"tag": "check_payment",
         "patterns": [
                "Do you accept credit cards", 
                "Can I use my card to pay",
                "Are credit or debit cards acceptable"
	 ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "replies": [
		"We accept Mastercard and VISA credit cards"
		]
            }
         ]
        }
    ]
}
```

and upload your changes

```
curl -i http://in10t.org/upload -X POST -F name=intents_orders.json -F access_token="your_token" -F account=foo -F persona=Demo -F files=@intents_orders.json
```

And now we can ask more questions

```
callBot("can I use my Mastercard?", '1234')

{
  "response": "We accept Mastercard and VISA credit cards",
  "response_type": 1
}
```

***

### Step 5 Prepare external web-service to get order information

Returning now to our 'check_orders' intent, it needs to lookup order information in _your_ system, this means it needs to make a web-service call to find out if the customer has a pending order.

You can setup a web-service anyway you like, in this demo we'll use [pythonanywhere](https://www.pythonanywhere.com), get your own account for free and try it out. Create a **Flask web-app** and insert the web-service call as follows:

**flask_app.py**

```
# Bot helper functions as external services calls

#!flask/bin/python
from flask import Flask, jsonify, abort, make_response, request
import httplib2
from datetime import datetime
http = httplib2.Http()

app = Flask(__name__)

# a dictionary of user/order data, could have been loaded from database, file, etc.
customer_orders = [{"userID": "1234", "order": "2 widgets Acme Corp, pickup:03/02/2017"},
                   {"userID": "5678", "order": "1 rivet AAA Inc., pickup:01/09/2017"}]
@app.route('/')
def hello_world():
    return 'Hello World (from Flask!)'

@app.route('/call', methods=['POST'])
def echo_session():
    d = datetime.now()
    today = d.strftime("%m/%d/%Y")

    # curl -i http://...pythonanywhere.com/call -X POST -d '{"userID":"1234", "session":{}}' -H "Content-Type: application/json"
    # return pending order info
    if request.json and 'userID' in request.json and 'session' in request.json:
        # in10t framework will pass the session
        session = request.json['session']

        if request.json['userID'] in [i['userID'] for i in customer_orders]:
            order = ([i for i in customer_orders if i['userID'] == request.json['userID']])
            if order:
                # we add our order info to the session
                session['order'] = {'date': today, 'value': order[0]['order']}

        return jsonify({'session': session}), 201

    if not request.json or not 'session' in request.json:
        abort(400)


@app.errorhandler(404)
def not_found(error):
    return make_response(jsonify({'error': 'Not found'}), 404)

if __name__ == '__main__':
    app.run(debug=True)

```

You can ping this service to make sure it works, be sure to use user prefix to pythonanywhere in the url

```
curl -i http://you.pythonanywhere.com/call -X POST -d '{"userID":"1234", "session":{}}' -H "Content-Type: application/json"

{
  "session": {
    "order": {
      "date": "02/20/2017", 
      "value": "2 widgets Acme Corp, pickup:03/02/2017"
    }
  }
}


```
Notice what's returned is _an extension of the session dictionary_ passed to the service, a date/value pair for the element 'order'. This is important because the in10t framework will pass the actual session dictionary that exists at the time of the intent and then the returned session information can be reasoned upon.

We are now ready to make the external call from our intent.

***

### Step 6 Call external service from within intent

Let's enhance our 'check_orders' intent to check for orders and respond accordingly:

**intents_orders.json**
```
        {"tag": "check_orders",
         "patterns": [
		"What's the status of my order",
                "Want to check on my orders",
		"Can I get an update on my orders"
	 ],
         "responses": [
            {"order": 0,
             "condition": "True",
             "note": "make external call to load order info into session",
             "actions": [
		"call_external(url='http://you.pythonanywhere.com/call', data={'userID':self.userID}))"
		]
            },
            {"order": 10,
             "condition": "element_in('order','session')",
             "note": "if order element is in session then we have pending order",
             "replies": [
		"The pending order is @session.order"
		]
            },
            {"order": 20,
             "condition": "not element_in('order','session')",
             "note": "if order element is not in session then we don't have a pending order",
             "replies": [
		"There are no pending orders",
                "No pending orders at this time",
                "We have no orders for you that are pending"
		]
            }
         ]
        },
```

Notice the syntax error in the call_external()? we're doing this on purpose to show debugging.

```
callBot("can I check on my order?", '1234', debug=True)
{
  "debug": [
    "intent: ('check_orders', 0.99556506930026634)", 
    "0: condition: True", 
    "Error in action: call_external(url='http://you.pythonanywhere.com/call', data={'userID':self.userID}))", 
    "Error: invalid syntax (<unknown>, line 1)", 
    "10: condition: element_in('order','session')", 
    "20: condition: not element_in('order','session')"
  ], 
  "response": "There are no pending orders", 
  "response_type": 0
}
```
After removing the extra ) parenthesis in call_external we can see the intent response:

```
callBot("can I check on my order?", '1234', debug=True)
{
  "debug": [
    "intent: ('check_orders', 0.99556506930026634)", 
    "0: condition: True", 
    "0: actions response: call_external(url='http://you.pythonanywhere.com/call', data={'userID':self.userID})", 
    "10: condition: element_in('order','session')", 
    "20: condition: not element_in('order','session')"
  ], 
  "response": "The pending order is 2 widgets Acme Corp, pickup:03/02/2017", 
  "response_type": 0
}
```

As our next step we'll add another stateful conversational intent.

***

### Step 6 Add a stateful intent

We'll add to our intents_orders structure with a way of handling an open question related to an order. If the user indicates s/he has a question we'll prompt them for it and save it. If an open question already exists we'll acknowledge that with context.

```
        {"tag": "ask_question",
         "patterns": [
		"I have a question about my order",
                "Can somebody answer a question for me",
		"I'm wondering if something is possible",
                "Would like to speak with someone about this"
	 ],
         "responses": [
            {"order": 10,
             "condition": "element_in('question', 'user')",
             "replies": [ "We know you have a pending question from [date(last(#user.question))] and are on it",
                          "We are still working on the question you asked on [date(last(#user.question))]" ]
            },
            {"order": 50,
             "condition": "True",
             "asks": [
		"Please tell us about your question in one sentence and we'll get back to you shortly",
                "What's your question? We will get back to you promptly",
                "Tell us your question, we'll be sure to get an answer soon"
		     ],
             "variable": "user_question",
             "type": "text"
            },
            {"order": 100,
             "condition": "element_in('user_question', 'session')",
             "replies": [ "Thank you", "We'll get an answer for you soon", "Thanks, someone will get back to you" ],
             "actions": [ "element_set('user', 'question', @session.user_question)" ]            }
         ]
        },
```

After we upload this change we can converse about pending order questions.

```
$ python
>>> from callBot import callBot
>>> callBot("Hi", "1234")
{'response': 'Greetings Jim Bean', 'response_type': 0}
>>> callBot("I have some questions about my order", "1234")
{'response': "We know you have a pending question from 02/19/2017 and are on it, Tell us your question, we'll be sure to get an answer soon", 'response_type': 0}
>>> callBot("yes wondering if I can pick it up a week later, please contact me if that's not ok, thanks", "1234")
{'response': 'Thanks, someone will get back to you', 'response_type': 0}
>>> 
```

Notice the ""We know you have a pending question from [date(last(#user.question))] and are on it" transformed to show the date of the last in the time-series of user.question. In this way you can reference any value or date for a data element over time.

***

Here's an example of new user on-ramp, using iPython notebook and our convenience function.

<img src="http://in10t.org/images/NewUserOnramp.png" width="600">

Notice the 'response_type' of 1 when a predictive classification of the intent was necessary, whereas of 0 in cases where a pattern matched.


