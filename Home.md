![in10t logo](http://in10t.org/images/in10t.png)
# Welcome to in10t documentation

## Quick start - _4 simple steps_ to "Hello World"

Use your favorite web-services client, browser add-on or curl
For Chrome we recommend [Advanced Rest Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo?hl=en-US)

### Step 1
**Register** using your cell # (insert your cell # instead of '1115559999')
> $ curl -i -H "Content-Type: application/json" -X POST -d '{"cellnum":"1115559999"}' http://in10t.org/register

response:
` { "status": "ok" } `

### Step 2
**Setup** your account using the code sent in prior step
> $ curl -i -H "Content-Type: application/json" -X POST -d '{"code":"1234", "account":"foo", "cellnum":"1115559999"}' http://in10t.org/setup

### Step 3
**Create** your first bot persona
> $ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first"}' http://in10t.org/create

### Step 4
**Call** your bot
> $ curl -i -H "Content-Type: application/json" -X POST -d '{"access_token":"your_token", "account":"foo", "persona":"first", "userID":"1234",  "msg":"hello"}' http://in10t.org/call

response:
> {
  "response": "Hello", 
  "response_type": 0
}



