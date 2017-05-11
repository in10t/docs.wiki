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
