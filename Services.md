<img src="http://in10t.org/images/in10t.png" width="250">

# Services

in10t services end-points

___

### /Register
Register with in10t using your cell #
```
$ curl -i http://in10t.org/register -X POST -d '{"cellnum":"1115559999"}' -H "Content-Type: application/json"
```

response:

` { "status": "ok" } `

___

### /Setup
Setup your account
```
$ curl -i http://in10t.org/setup -X POST -d '{"code":"1234", "account":"foo", "cellnum":"1115559999"}' -H "Content-Type: application/json" 
```

response:

`{ "access_token": "xyzabcdefg", 
  "status": "ok" } `

___

### /Create
Create a persona in your account
```
$ curl -i http://in10t.org/create -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first"}' -H "Content-Type: application/json"
```

response:

`{ "status": "persona successfully created" }`

___

### /Call
Call the persona for a response

We'll use a simple Python convenience function to encapsulate our call endpoint

**callBot.py**
```
import requests, json

URL = 'http://in10t.org/call'
# insert your credentials here
ACCESS_TOKEN = 'your_token'
ACCOUNT = 'foo'
# specify the persona
PERSONA = 'frst'

def callBot(msg, userID):
    if debug:
        payload = {"access_token":ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID, "msg":msg, "debug":""}
    else:
        payload = {"access_token":ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID, "msg":msg}
    headers = {'content-type': 'application/json'}
    response = requests.post(URL, data=json.dumps(payload), headers=headers)
    if response.ok:
        return response.json()
```

```
$ python
Python 3.5.2 (default, Sep 10 2016, 08:21:44) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from callBot import *
>>> callBot("hi", "1234")
{'response': 'Hi, thanks for checking in', 'response_type': 0}
```

or

```
 $ curl -i http://in10t.org/call -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"hello"}' -H "Content-Type: application/json"
```

response:

`{"response": "Hello Jim, thanks for checking in", 
  "response_type": 0}`

use escape sequence '\'' (single-quote, backslash, single-quote, single-quote) to embed single quotes into the sentence, eg. "msg":"What\''s up?"
___

### /Download
Download an intent file from your account/persona
```
curl -i http://in10t.org/download -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "file":"intents_foo.json"}' -H "Content-Type: application/json" > intents_foo.json
```

response:

`(the file contents)`

___

### /Download (list)
List files for your account/persona
```
curl -i http://in10t.org/download -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "file":"?"}' -H "Content-Type: application/json" > intents_foo.json
```

response:

`(your intent and data directory contents)`

___

### /Upload
Upload an intent file to your account/persona
(the -F params are for a multi-part form post with file)
```
curl -i http://in10t.org/upload -X POST -F name=intents_foo.json -F access_token="your_token" -F account=foo -F persona=first -F files=@intents_foo.json 
```

response:

`(the file contents)`

If you want changed files in your directory to automatically be uploaded use this bash script:

**x.sh**
```
#!/bin/bash
inotifywait -m ./*.json -qre close_write,create,delete |
    while read path action file; do
        echo "$path changed via '$action'"
        curl -i -X POST -F name=$path -F access_token="your_token" -F account=MyAccount -F persona=Demo -F files=@$path http://in10t.org/upload
    done

$ chmod u+x x.sh
$ ./x.sh
./onramp.json changed via 'CLOSE_WRITE,CLOSE'
HTTP/1.1 100 Continue

HTTP/1.0 201 CREATED
Content-Type: application/json
Content-Length: 75
Server: Werkzeug/0.11.15 Python/3.4.3
Date: Mon, 20 Feb 2017 20:38:54 GMT

{
  "status": "upload successful to ../Bot/MyAccount/Demo/./onramp.json"
}
```

___
### /Status
Get status for intent synapse recalculations
```
curl -i http://in10t.org/status -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"first"}' -H "Content-Type: application/json"
```
response:
```
{
  "status": "No synapse recalculations in progress"
}
```

___
### /Eval
Get status for intent synapse recalculations
```
curl -i http://in10t.org/eval -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"first", "action":"@user.name"}' -H "Content-Type: application/json"
```
response:
```
"Amy Smith"
```
