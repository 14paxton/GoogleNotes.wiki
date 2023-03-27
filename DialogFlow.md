# GoogleDialogFlow
repo for GoogleDialogFlow

1)

> Identify the roles, both the customers and your virtual agent, as well as all the potential use cases your virtual agent will need to address. Right personas, both 
> for customers and virtual agents, so that conversations will take a natural shape. Model user agent interactions to help identify user requirements, handle all 
> possible expected and don't forget unexpected user scenarios, that could occur for your business.

2)

> In order to understand why the customers reaching out to you, you'll need to be able to break down the individual parts of the conversation. The conversation will 
>  include representative words and phrases, and you can use these to dissect and interpret the customer's needs and how you respond. There are three important parts 
> to a conversation. Intense, identifying what the customer needs or wants you to do for them. Entities, identifying a thing the customer is referring to, and  
>  parameters setting the variable of the thing the customer is referring to so that you can reference it later in the conversation.
# Key Terms
![](Capture.PNG)

# QUICK TID BITS

- params

  ```
   $intent.params.user-input,
   $session.params.user-input,
   $page.params.valid-input,
  ```

  ```
    $page.params.status = "FINAL"
   $page.params.parameter-id.status = "UPDATED"
   ```
- [functions](https://cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-append)

  ```
   $sys.func.CONCATENATE($session.params.user-authentication-map-key, $session.params.user-input)
   $sys.func.JOIN(", ", $session.params.user-authentication-map)
   $sys.func.TO_TEXT($session.params.user-authentication-map)
   $sys.func.SUBSTITUTE("$sys.func.TO_TEXT($session.params.user-authentication-map)" , " { ", "PP")
   "$sys.func.ADD($session.params.verify-member-attempt, 1)"
  ```

```
($sys.func.GET_FIELD($session.params, phone-number) != null OR $sys.func.GET_FIELD($session.params, last-4-ssn) != null) AND $session.params.member-verified != true AND $sys.func.GET_FIELD($session.params, security-code) = null
```

***

# [API Docs C# Client](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Dialogflow.Cx.V3/latest)

# Intents
> A couple of things to look for:

- Note that as you enter your training phrase, Dialogflow CX will automatically annotate your entities. If it doesn't do so, you may need to 
    update your entity (by adding a synonym) or by manually annotating the training phrase yourself.
    Shorter training phrases: Dialogflow's NLU system can also work with shorter training phrases and we have provided a couple of examples 
    here.
- Over-training: Too many training phrases for an intent may cause over-training and a less desirable result. It is best practice to use 
  iterative and incremental testing and add in training phrases in the case that there isn't an intent matched.

***

# Parameters
## [Presets](https://cloud.google.com/dialogflow/cx/docs/concept/fulfillment#param-preset)
You can use a fulfillment to provide presets that set or override current parameter values. These presets will be applied before resolving static response messages or calling a webhook.

You can also use [system functions](https://cloud.google.com/dialogflow/cx/docs/reference/system-functions) to preset the parameter to a dynamically generated value.

| Parameter 	| Value                                          	|
|-----------	|------------------------------------------------	|
| now       	| ```$sys.func.NOW()```                       	|
| counter   	| ```$sys.func.ADD($session.params.counter, 1)```      	|
| new-cost  	| ```$sys.func.IDENTITY($session.params.other-cost)``` 	|
| member-verified         |  $sys.func.IF("$session.params.member-found-count < 2 AND $session.params.member-found = true",  true,  false)"                       |

***

# GitHub

- access token = ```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```

## Create Repo

- GitHub repository URL:     
  (for example: <https://api.github.com/repos/<repository_owner>/<repository_name>>)

> GitHub personal token. If you use a fine-grained personal access token, you need the > following permissions access:

- ```Repository Permissions > Contents: Read and write```

- ```Repository Permissions > Metadata: Read-only (should be auto-selected after selecting Contents permission)```

***

# [Webhooks](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/WebhookRequest)
## request
```json
"detectIntentResponseId": string,
  "languageCode": string,
  "fulfillmentInfo": {
    object ([FulfillmentInfo](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/WebhookRequest#FulfillmentInfo))
  },
  "intentInfo": {
    object ([IntentInfo](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/WebhookRequest#IntentInfo))
  },
  "pageInfo": {
    object ([PageInfo](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/PageInfo))
  },
  "sessionInfo": {
    object ([SessionInfo](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/SessionInfo))
  },
  "messages": [
    {
      object ([ResponseMessage](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/Fulfillment#ResponseMessage))
    }
  ],
  "payload": {
    object
  },
  "sentimentAnalysisResult": {
    object ([SentimentAnalysisResult](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/WebhookRequest#SentimentAnalysisResult))
  },

  // Union field query can be only one of the following:
  "text": string,
  "triggerIntent": string,
  "transcript": string,
  "triggerEvent": string
  // End of list of possible types for union field query.
}
```

## dialog flow request body
```json
{"sessionInfo": {
   "parameters": {
     "item": "tshirt"
   }
 },
 "fulfillmentInfo": {
       "tag": "confirm"
 }
}
```

## post request
```curl -X POST -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "x-goog-user-project: dialogflow-378918" -H "Content-Type: application/json; charset=utf-8" -d '{"queryInput": {"event": {"event": "custom-event"},"languageCode": "en"}, "queryParams": {"timeZone": "America/Los_Angeles"}}' "https://us-central1-dialogflow.googleapis.com/v3/projects/dialogflow-378918/locations/us-central1/agents/340fe3aa-6e96-4ac3-b61b-00c79bd55733/sessions/1ca764-0e7-a39-581-11093b511 :detectIntent"```

***
# Agent Handoff

Select Live agent handoff from the Add dialogue option dropdown.

Add dialogue option dropdown menu

This will result in an area to provide a custom JSON message.

Live agent handoff text field

Every target live agent system is different. Refer to the system's documentation as to what message format will be necessary to add to provide the proper communication parameters.

As an example, if you're using [Business Messages](https://developers.google.com/business-communications/business-messages), the format that you'd enter here would look something like this:

{
   "userStatus": {
    "requestedLiveAgent": true
}
}
Copied!
Please check the Business Messages documentation for the precise JSON message.

For more information on Business Messages live agent handoff formats, see [Handoff from bot to live agent](https://developers.google.com/business-communications/business-messages/guides/how-to/message/conversations/bot-live-agent-handoff?hl=en).

***

# Quick Notes/References

- [Prebuilt Agents](https://dialogflow.cloud.google.com/cx/projects/dialogflow-378918/locations/us-central1/agents/96cc3d6a-66e6-4fb2-a065-4b1132fd905a/prebuilt)
- [Console/Shell in Browser](https://shell.cloud.google.com/?hl=en_US&fromcloudshell=true&show=terminal)
- [Customizable chat Dialog and Facebook integration](https://cloud.google.com/dialogflow/cx/docs/concept/integration/dialogflow-messenger#suggestion_chip_response_type?utm_source=codelabs&utm_medium=et&utm_campaign=CDR_lee_aiml_leedialogflowlabs_cx_&utm_content=-)
- [internationalization (I18N)](https://cloud.google.com/dialogflow/cx/docs/concept/agent-multilingual)
  - [Language References](https://cloud.google.com/dialogflow/cx/docs/reference/language)
