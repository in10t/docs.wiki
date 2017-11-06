<img src="http://in10t.org/images/in10t.png" width="250">

# What is this about?

**in10t is a Cloud based service that let's you build real conversational responses.**

***

**Conversational Users Interfaces** (CUI) are the new paradigm shift for applications.

In a CUI you converse with people and machines, the latter we will refer to as '_auto-response_', with 'chat-bot' as the somewhat sloppy colloquial term.

Conversations are obviously not random, they are not solely a collection of stateless transactional exchanges, like '_Alexa what's the weather tomorrow?_', and they are not entirely probabilistic sequences, as an [RNN/LSTM](https://deeplearning4j.org/lstm) approach might think (pun intended).

**A real conversation between two people** has properties which a CUI needs to deliver on:
* some parts (intents) of a conversation are probabilistic
* some intents of a conversation are structured
* some aspects of a conversation are about acquiring information
* some aspects of a conversation are about delivering information
* some responses are human or human augmented

***

Let's look at a common conversation, between a customer and an 'expert' providing help on a service, in this case the service is **island moped rentals** ('IMR').

    customer: hello there
         IMR: Hi, how can I help you today?

    customer: can I reserve a moped this weekend?
         IMR: happy to help you with that, I don't believe you've rented with us before, correct?

Right up front we have a probabilistic intent (a greeting), which generated a simple response. Most auto-response frameworks handle this quite well. Same with the follow-on question, another probabilistic intent (a specific question). The response here is significant as it deals with the element of *context*: if the customer (name, cell #) is an existing customer then the answer is different than if they are new. This is crucial.

Therefore what we have even from the very beginning of a real conversation is a *contextual* response, the context is **not**, again: not in the conversation but rather in some other existing 'system'.

Here, in a trivial example we see the failure of so-called 'end-to-end' approaches, which deal only with probabilistic sequences of words. The slightest whiff of context renders them inept.

The conversation continues:

    customer: no I've not been here before
         IMR: ok thanks for visiting Island Mopen Rentals, can I ask you a couple of questions?

    customer: go ahead
         IMR: what is your name?

    customer: Jim Bean
         IMR: Hi Jim, are you renting alone or with a group?

    customer: we need 2 mopeds on Saturday
         IMR: ok, what time would you be starting your rental?

    customer: do you take mastercard?
         IMR: yes we accept credit cards, what time would you be starting your rental

    customer: 10am
         IMR: Jim, do you have experience with mopeds or motorcycles?

    customer: no experience
         IMR: ok thank you for that info

What's happening here is a canonical example of a **structured conversational pathway**. There are a series of questions that need answers in order for something useful to take shape.

This pattern exists in most conversations, someone needs to understand some context in order to deliver value in the dialog. Context is often the product of explicit questions and questions are often sequenced in a pathway with 'branching'.

Notice also the question about credit cards was a deviation from the pathway. This happens very often in real conversations, the customer is not a robot. The probabilistic intent to handle the credit card question provided a response and then handed the conversational flow back to the structured pathway, seamlessly.

Some of the customer messages in this conversation are pieces of information needed by the moped rental service. They could have been entered using multiple-choice, date-picker, etc. (formatted entry) or free-form (entity extraction).

Some of the responses contained information specific to a question. In this way useful information flows in each direction in the conversation, and much of this is a non-trivial achievement (if possible) in many chat-bot frameworks.

***

**in10t is a framework for building conversational responses**

**in10t auto-response is bimodal**: probabilistic (neural-network intent classification) and structured pathways (rules based). Context is captured in the conversation and accessible within an intent response (with either modality).

The in10t framework is:
*  **extensible**: an intent can call out to your services to get additional context
*  **contextual**: context can be embedded within intents, responses, patterns, rules
*  **in the Cloud**: nothing to install and maintain
*  **re-entrant**: conversations can flow between probabilistic and structured
*  **modular**: intents can easily be chained
*  **textual**: intent definitions are not restricted to visualizations (nice for demos but don't scale)
*  **fun**: experiment with responses that improve the conversational flow

The framework can be 'shimmed' to work with SMS, FB Messenger or other messaging clients.

<img src="http://in10t.org/images/quick-replies.png" width="250">


***

[Give it a try...](https://github.com/in10t/docs/wiki)











