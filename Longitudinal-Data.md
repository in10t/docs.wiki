<img src="http://in10t.org/images/in10t.png" width="250">

# Longitudinal Data

The in10t framework is a Cloud-based auto-response service, allowing you to build stateful intents for chat-bots.

## Data

The key to stateful intents is longitudinal data. Each user that has provided some information (eg. their name) has data in a file named 'data/user_1234.json' where '1234' is their user #.

You can see files for a given persona/user with the /download endpoint with the '?' file parameter:

```
curl -i http://in10t.org/download -X POST -d '{"file":"?", "access_token":"your_token", "account":"MyAccount", "persona":"first"}' -H "Content-Type: application/json"
```

```
{
  "files": [
    "intents.json", 
    "intents_orders.json", 
    "intents_onramp.json", 
    "intents_mopeds.json", 
    "intents_questions.json", 
    "data/user_1234.json"
  ]
}
```
You can easily view the data file for the user as follows:

```
curl -i http://in10t.org/download -X POST -d '{"file":"data/user_1234.json", "access_token":"your_token", "account":"MyAccount", "persona":"first"}' -H "Content-Type: application/json"```
```

```
{
    "first_name": [
        {
            "date": "05/11/2017",
            "value": "Jim"
        }
    ],
    "name": [
        {
            "date": "05/11/2017",
            "value": "Jim Beans"
        }
    ]
}
```
