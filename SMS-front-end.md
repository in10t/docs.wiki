<img src="http://in10t.org/images/in10t.png" width="250">
# SMS front-end

We can front-end in10t for SMS messaging using Twilio

We can create a simple wrapper for our web-services call, from our quick-start guide.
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
    response = requests.post(url, data=json.dumps(payload), headers=headers)
    return response.json()
```
___

```
from flask import Flask, request, redirect
import twilio.twiml

app = Flask(__name__)

@app.route("/", methods=['GET', 'POST'])
def message():
    msg_from = request.values.get("From", None)
    msg_to = request.values.get("To", None)
    msg = request.values.get("Body", None)

    response, response_type = bots.call_bot(msg_from, msg, restore=True)

    resp = twilio.twiml.Response()
    resp.message("Hello World")
    return str(resp)

if __name__ == "__main__":
    app.run(debug=True)
```

