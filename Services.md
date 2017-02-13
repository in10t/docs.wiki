<img src="http://in10t.org/images/in10t.png" width="250">
# Services

in10t services end-points
___

### /Register
(note: insert your cell # instead of '1115559999')
```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"cellnum":"1115559999"}' http://in10t.org/register
```

response:

` { "status": "ok" } `

___

### /Setup
(note: insert your account name instead of 'foo' and use code sent in prior step )

```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"code":"1234", "account":"foo", "cellnum":"1115559999"}' http://in10t.org/setup
```

response:

`{ "access_token": "xyzabcdefg", 
  "status": "ok" } `

___

### /Create
(note: insert your access token in the payload)
```
$ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first"}' http://in10t.org/create
```

response:

`{ "status": "persona successfully created" }`


___

### /Call

```
 $ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"hello"}' http://in10t.org/call
```

response:

`{"response": "Hello Jim, thanks for checking in", 
  "response_type": 0}`

___
