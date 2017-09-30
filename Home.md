<img src="http://in10t.org/images/in10t.png" width="250">

# Documentation 


## [Table of Contents](https://github.com/in10t/docs/wiki/Table-of-Contents)

## Quick start - 4 simple steps to "Hello World"

To use the in10t framework, make **REST** calls from **code**, from your favorite **web-services client**, browser REST **add-on** or **curl**

For Chrome we recommend [Advanced Rest Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo?hl=en-US)

In this introduction we'll use curl so you can see each call cleanly.
___

### Step 1: Register using **your cell # **
(note: insert your cell # instead of '1115559999')

> $ curl -i http://in10t.org/register -X POST -d '{"cellnum":"1115559999"}' -H "Content-Type: application/json" 

response:

` { "status": "ok" } `

You'll receive a text message on your cell with your **access code**.
___

### Step 2: Setup your account
(note: insert your account name instead of 'foo' and **use code sent in prior step** )

> $ curl -i http://in10t.org/setup -X POST -d '{"code":"1234", "account":"foo", "cellnum":"1115559999"}' -H "Content-Type: application/json"

response:

`{ "access_token": "your_token", 
  "status": "ok" } `

Make note of your **access token**, you will use this alongside your **account name** for services calls

___

### Step 3: Create your first bot persona 
(note: insert your **account name** instead of 'foo' and use your **access token**)

Use a name for your bot persona, refer to this name instead of 'first'. Your bot can have multiple persona, each with its own intents.

> $ curl -i http://in10t.org/create -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first"}' -H "Content-Type: application/json"


response:

`{ "status": "persona successfully created" }`

You now have a Bot persona which you can customize and create Bots from.

___

### Step 4: Call your bot for the first time


> $ curl -i http://in10t.org/call -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"hello"}' -H "Content-Type: application/json"


response: (the default persona asks for the caller's name and then remembers it)

`{"response": "What is your full name?", 
  "response_type": 0}`


> $ curl -i http://in10t.org/call -H -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"Jim Bean"}' "Content-Type: application/json" 

response:

`{"response": "Appreciate that info, thanks", 
  "response_type": 0 }`


> $ curl -i http://in10t.org/call -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"Hello"}' -H "Content-Type: application/json"

response:

`{"response": "Hello Jim, thanks for checking in", 
  "response_type": 0}`

___

## Here's a convenience script to use for Bot messages
replace your token, account and persona in the curl statement

```
#!/bin/bash
curl -i http://in10t.org/call -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"'"$1"'"}' "Content-Type: application/json"
```
example:
```
$ ./msg.sh "are you a robot?"
HTTP/1.1 201 CREATED
Content-Type: application/json
Content-Length: 59
Date: Sat, 30 Sep 2017 16:29:24 GMT

{
  "reply": "I have a big heart", 
  "response_type": 0
}
```

___

## Here's the same call from Python
```
import requests, json

URL = 'http://0.0.0.0:5000/call'
# insert your credentials here
ACCESS_TOKEN = '4417ace428'
ACCOUNT = 'MyAccount'
# specify the persona
PERSONA = 'one'

def callBot(msg, userID):
    payload = {"access_token":ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID,  "msg":msg}
    headers = {'content-type': 'application/json'}
    response = requests.post(URL, data=json.dumps(payload), headers=headers)
    return response.json()

callBot("Hi", '1234')
```

response:

`{'response': 'Hello', 'response_type': 0}`


___

## Here's the same call from Chrome Rest Client add-on
![ARC example1](http://in10t.org/images/ARCexample1.png)
![ARC example2](http://in10t.org/images/ARCexample2.png)