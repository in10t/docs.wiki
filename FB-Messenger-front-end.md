A Flask web-app to route messages to/from FB messenger

Handles standard messaging as well as 'quick-reply' buttons for multiple-choice responses

<img src="http://in10t.org/images/quick-replies.png" width="250">

***


```
import requests
import json
from flask import Flask, request

URL = 'http://in10t.org/call'
# insert your credentials here
IN10T_ACCESS_TOKEN = "441...A28"
ACCOUNT = "MyAccount"
# specify the persona
PERSONA = 'IMR'

def callBot(msg, userID, debug=False):
    payload = {"access_token":IN10T_ACCESS_TOKEN, "account":ACCOUNT, "persona":PERSONA, "userID":userID, "msg":msg, "debug":debug}
    headers = {'content-type': 'application/json'}
    response = requests.post(URL, data=json.dumps(payload), headers=headers)
    if response.ok:
        return response.json()

# FB messenger credentials
ACCESS_TOKEN = "EAAWLtKToB...NMzVgQZDZD"

app = Flask(__name__)

@app.route('/', methods=['GET'])
def verify():
    # when the endpoint is registered as a webhook, it must echo back
    # the 'hub.challenge' value it receives in the query arguments
    if request.args.get("hub.mode") == "subscribe" and request.args.get("hub.challenge"):
        if not request.args.get("hub.verify_token") == 'foo':
            return "Verification token mismatch", 403
        return request.args["hub.challenge"], 200

    return 'Hello World (from Flask!)', 200

# structure the FB Messenger quick-reply multiple-choices
def quick_reply(msg, values):
    j = json.loads('{ "text": "' +msg +'", "quick_replies":[] }')
    for v in values:
        j['quick_replies'].append({"content_type":"text", "title":v, "payload":v})
    return j

def reply(user_id, msg, values=None):
    if not values:
        data = { "recipient": {"id": user_id}, "message": {"text": msg} }
    else:
        data = { "recipient": {"id": user_id}, "message": quick_reply(msg, values) }

    requests.post("https://graph.facebook.com/v2.6/me/messages?access_token=" + ACCESS_TOKEN, json=data)


@app.route('/', methods=['POST'])
def handle_incoming_messages():
    data = request.json
    if 'message' not in data['entry'][0]['messaging'][0]:
        return "ok"

    sender = data['entry'][0]['messaging'][0]['sender']['id']
    message = data['entry'][0]['messaging'][0]['message']['text']

    # prepare in10t request
    response = callBot(message, sender, debug=False)
    values = None
    if 'values' in response:
        values = response['values']
    reply(sender, response['reply'], values)

    return "ok"

if __name__ == '__main__':
    app.run(debug=True)
```