<img src="http://in10t.org/images/in10t.png" width="250">
# SMS front-end

We can front-end in10t for SMS messaging using Twilio

We can create a simple wrapper for our web-services call, [from our quick-start guide](https://github.com/in10t/docs/wiki).
###callBot.py###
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
# Twilio account info
account_sid = "AC11ba41d6..."
auth_token = "6789333f6f..."
account_num = "..."

from flask import Flask, request, redirect
import twilio.twiml
import callBot

app = Flask(__name__)

@app.route("/", methods=['GET', 'POST'])
def message():
    msg_from = request.values.get("From", None)     # the user's cellnum
    msg_to = request.values.get("To", None)         # your service's number
    msg = request.values.get("Body", None)          # the message sent from user

    # get the inbound message via twilio service
    message = twilio.twiml.Response()

    # call our in10t framework, use the cell # as userID
    response, response_type, debug = callBot(message, msg_from)

    # send back response
    client.messages.create(to=msg_from, from_= account_num, body=response)

    return

if __name__ == "__main__":
    app.run(debug=True)

```

