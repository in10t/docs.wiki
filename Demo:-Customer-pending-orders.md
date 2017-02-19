<img src="http://in10t.org/images/in10t.png" width="250">
# Demo: Help customers with pending orders

Step-by-step creation of a chat-bot to help customers check on pending orders.

The conversational patterns in this example will show:
* working with intents structures
* use of contextual information in responses
* intent chaining
* external service calls

### Step 1 Create a new persona

(note: use your access_token and account name)
```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"Demo"}' http://in10t.org/create
```

`{
  "status": "persona successfully created"
}
`

### Step 2 Download intents files

It's useful to see the list of default intents files from our persona create step above. To do this we use the /download endpoint with a "file":"?" parameter.

```
curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"4417ace428", "account":"MyAccount", "persona":"Demo", "file":"?"}' http://in10t.org/download
```
`{
  "files": [
    "intents_questions.json", 
    "intents.json", 
    "onramp.json"
  ]
}
`
