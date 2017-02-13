<img src="http://in10t.org/images/in10t.png" width="250">
# SMS front-end

We can front-end in10t for SMS messaging using Twilio

```
from flask import Flask, request, redirect
import twilio.twiml

app = Flask(__name__)

@app.route("/", methods=['GET', 'POST'])
def hello_monkey():
    """Respond to incoming calls with a simple text message."""

    resp = twilio.twiml.Response()
    resp.message("Hello World")
    return str(resp)

if __name__ == "__main__":
    app.run(debug=True)
```

