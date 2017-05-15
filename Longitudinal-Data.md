<img src="http://in10t.org/images/in10t.png" width="250">

# Longitudinal Data

The in10t framework is a Cloud-based auto-response service, allowing you to build stateful intents for chat-bots.

## Data

The key to stateful intents is longitudinal data. Data captured over time is called a 'time-series' and is a list of date/value pairs. 

Each user that has provided some information (eg. their name) has data in a file named 'data/user_1234.json' where '1234' is their user #.

Data is accessed by named elements within namespaces, for example: **user.name**

You can define any number of namespaces, the **'session'** namespace will not have long-term persistence and be used for session information.

### Some common syntax used with longitudinal data

```@namespace.element```  the most recent value

```#namespace.element```  the list of values over time

```first(#namespace.element)```   the first value

```date(last(#namespace.element))```   the date of the last value

```avg(#namespace.element)```   the average value (if integers)

***

You can see files for a given persona/user with the /download endpoint with the '?' file parameter:

```
curl -i http://in10t.org/download POST -d '{"file":"?", "access_token":"your_token", "account":"MyAccount", "persona":"first"}' -H "Content-Type: application/json"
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
curl -i http://in10t.org/download POST -d '{"file":"data/user_1234.json", "access_token":"your_token", "account":"MyAccount", "persona":"first"}' -H "Content-Type: application/json"```
```

```
{
    "first_name": [
        {
            "date": "05/11/2017",
            "value": "Amy"
        }
    ],
    "name": [
        {
            "date": "05/11/2017",
            "value": "Amy Smith"
        }
    ]
}
```

Let's view the first name through an action:

```
curl -i http://0.0.0.0:5000/eval -X POST -d '{"action":"@user.first_name", "access_token":"your_token", "account":"MyAccount", "persona":"first", "userID":"1234"}' -H "Content-Type: application/json"
```

```
"Amy"
```

Let's try setting a namespace.element, we'll use the action ```element_set('session', 'variable', 'foo')``` however in the curl command it will be necessary to escape double-quotes for each parameter, as follows:

```
curl -i http://0.0.0.0:5000/eval -X POST -d '{"action":"element_set(\"session\", \"variable\", \"foo\", "access_token":"your_token", "account":"MyAccount", "persona":"first", "userID":"1234"}' -H "Content-Type: application/json"
```

We can now see the new longitudinal data:

```
curl -i http://0.0.0.0:5000/eval -X POST -d '{"action":"@session.variable", "access_token":"your_token", "account":"MyAccount", "persona":"first", "userID":"1234"}' -H "Content-Type: application/json"
```

```
"foo"
```

Try setting the variable with another value and then view the list of longitudinal values with ```#session.variable```

You can check if an element exists in a namespace with: ```element_in('element','namespace')``` this is typically used in a **condition**. Of course you can also check the absence of an element with ```not element_in('element','namespace')```


