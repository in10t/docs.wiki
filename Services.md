<img src="http://in10t.org/images/in10t.png" width="250">
# Services

in10t services end-points
___

### /Register
Register with in10t using your cell #
```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"cellnum":"1115559999"}' http://in10t.org/register
```

response:

` { "status": "ok" } `

___

### /Setup
Setup your account
```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"code":"1234", "account":"foo", "cellnum":"1115559999"}' http://in10t.org/setup
```

response:

`{ "access_token": "xyzabcdefg", 
  "status": "ok" } `

___

### /Create
Create a persona in your account
```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first"}' http://in10t.org/create
```

response:

`{ "status": "persona successfully created" }`

___

### /Call
Call the persona for a response

```
 $ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"hello"}' http://in10t.org/call
```

response:

`{"response": "Hello Jim, thanks for checking in", 
  "response_type": 0}`

use escape sequence '\'' (single-quote, backslash, single-quote, single-quote) to embed single quotes into the sentence, eg. "msg":"What\''s up?"
___

### /Dowload
Download an intent file from your account/persona
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "file":"intents_foo.json"}' http://0.0.0.0:5000/download > intents_foo.json
```

response:

`(the file contents)`

___

### /Dowload (list)
List files for your account/persona
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "file":"?"}' http://0.0.0.0:5000/download > intents_foo.json
```

response:

`(your intent and data directory contents)`

___

### /Upload
Upload an intent file to your account/persona
(the -F params are for a multi-part form post with file)
```
curl -i -X POST -F name=intents_foo.json -F access_token="your_token" -F account=foo -F persona=first -F files=@intents_foo.json http://0.0.0.0:5000/upload
```

response:

`(the file contents)`

___

