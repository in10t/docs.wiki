<img src="http://in10t.org/images/in10t.png" width="250">

# Actions

The in10t framework is a Cloud-based auto-response service, allowing you to build stateful intents for chat-bots.

## Intent Actions

An intent action is a valid statement that evaluates to a value. Often actions are evaluating or operating on variable. In the in10t framework variables are longitudinal elements (date/value pairs) within namespaces.

Here are some examples.

**True**  - "true"

**element_set('session', 'variable', 'foo')**   - sets an element (a variable) in session namespace to 'foo'

**element_set('session', 'adult', 0 if age(@user.dob) < 21 else 1 )**  - sets an element to 1 if user is adult age

**element_del('session', 'foo')** - deletes an element from the namespace

**refer_intent('what hours is the store open')** - refers to another intent by pattern

**restore_thread()** - returns conversation to pending question(s)

## Error handling

Errors in action definition will return an error, for example:

**$ curl -i http://in10t.org/eval -X POST -d '{"access_token":"your_token", "account":"MyAccount", "persona":"first", "action":"this is invalid"}' -H "Content-Type: application/json"**

**"'this' is not defined for expression 'this is invalid'"**
