<img src="http://in10t.org/images/in10t.png" width="250">

# Utilities: Front-ends and helper functions

### [SMS front-end](https://github.com/in10t/docs/wiki/SMS-front-end)

### [FB Messenger front-end](https://github.com/in10t/docs/wiki/FB-Messenger-front-end)

Convenience function for in10t services calls:

**callBot.py**
```
import requests, json

URL = 'http://in10t.org/call'
# insert your credentials here
ACCESS_TOKEN = 'your_token'
ACCOUNT = 'foo'
# specify the persona
PERSONA = 'frst'

def callBot(msg, userID, debug=False):
    if debug:
        payload = {"access_token":ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID, "msg":msg, "debug":""}
    else:
        payload = {"access_token":ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID, "msg":msg}
    headers = {'content-type': 'application/json'}
    response = requests.post(URL, data=json.dumps(payload), headers=headers)
    if response.ok:
        return response.json()
```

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