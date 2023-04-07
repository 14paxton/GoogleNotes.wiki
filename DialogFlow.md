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

## params

  ```
   $intent.params.user-input,
   $session.params.user-input,
   $page.params.valid-input,
  ```

  ```
    $page.params.status = "FINAL"
   $page.params.parameter-id.status = "UPDATED"
   ```
## [functions](https://cloud.google.com/dialogflow/cx/docs/reference/system-functions#func-append)

  ```
   $sys.func.CONCATENATE($session.params.user-authentication-map-key, $session.params.user-input)
   $sys.func.JOIN(", ", $session.params.user-authentication-map)
   $sys.func.TO_TEXT($session.params.user-authentication-map)
   $sys.func.SUBSTITUTE("$sys.func.TO_TEXT($session.params.user-authentication-map)" , " { ", "PP")
   "$sys.func.ADD($session.params.verify-member-attempt, 1)"
  ```

```
($sys.func.GET_FIELD($session.params, phone-number) != null 
    OR $sys.func.GET_FIELD($session.params, last-4-ssn) != null) 
    AND $session.params.member-verified != true 
    AND $sys.func.GET_FIELD($session.params, security-code) = null
```

```  $sys.func.ADD( $sys.func.TO_NUMBER( $session.params.total-questions-resolved) ,  $sys.func.TO_NUMBER(  $session.params.resolved))" ```

## when using func in parameter value be cognizant of quotation marks, they need to be there
``` 
$sys.func.IF("$session.params.account-found = null OR $session.params.account-found = false" , null , true)
$sys.func.IF("($session.params.current-flow = null AND $session.params.current-route = null)" , null, {name : $session.params.current-flow , route : $session.params.current-route} )
$sys.func.IF("$session.params.current-flow = null" , null , "{name : $session.params.current-flow , route : $session.params.current-route}")
{name : $sys.func.TO_TEXT($session.params.current-flow) , route : $sys.func.TO_TEXT($session.params.current-route)}  

```

## Here are possible ways to continue/resume a conversation by passing previously collected customer data from a previous conversation into a new conversation:

You can create a custom implementation using a [webhook](https://cloud.google.com/dialogflow/cx/docs/concept/webhook) wherein a function will store the [parameter](https://cloud.google.com/dialogflow/cx/docs/basics#parm) and [forms](https://cloud.google.com/dialogflow/cx/docs/basics#form) you collected and use that to continue the chat from where the user left off during a conversation flow or a [session](https://cloud.google.com/dialogflow/cx/docs/concept/session). In the [webhookResponse](https://cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3#webhookresponse) you can set the fulfillment_response, target_page fields and session_info field to update and send back the stored parameters you collected from the previous conversation. 
> Here’s an example of how to pass the session parameter, target page and fulfillment response from your webhook response:

```json
             {
                  sessionInfo: {
                       parameters: {
                                param1: {
                                      value: "sample1"
                                 }
                       }
                    },
                   targetPage: projects / <Project ID>/locations/<Location ID>/agents/<Agent ID>/flows/<Flow ID>/pages/<Page ID>,
                   fulfillment_response: {
                                  messages: [{
                                            text: [“This is where you left”],
                                   }]
                    }
               }
```     
     
> You can use [APIs or Client Libraries ](https://cloud.google.com/dialogflow/cx/docs/reference) to set the queryParams.parameters and queryParams.currentPage in the detectIntent method.

> Here’s a sample reference using [REST API](https://cloud.google.com/dialogflow/cx/docs/reference/rest) to set the [QueryParameters](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/QueryParameters) of the [detectIntent](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/projects.locations.agents.environments.sessions/detectIntent#request-body) method request body:

```
               {
                   queryParams: {
                          parameters: {
                                 param1: {
                                         value: "sample1"
                                  },
                         currentPage: projects/<Project ID>/locations/<Location ID>/agents/<Agent ID>/flows/<Flow ID>/pages/<Page ID>,
                         }
                     }
                 }
```


## [get the json key file from DialogFlow](https://support.woztell.com/portal/en/kb/articles/how-to-get-the-json-key-file-from-dialogflow)
1) Once in the Google Cloud Platform, go to IAM & admin > Service account  > Create service account 
2) Fill out the details of the service account and click on the button "create"
3) Select "DialogFlow API Admin" in the field "Role"
4) Now, once the creation of the service account is finalized, select it and     click on "Create Key"
5) Select JSON as "key type"
6) Download the new private key in JSON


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
## [Request](https://cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3beta1#webhookrequest)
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

## dialog flow  simple request body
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

## [Response Body](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/WebhookResponse)
```json
{
  "fulfillmentResponse": {
    object (FulfillmentResponse)
  },
  "pageInfo": {
    object (PageInfo)
  },
  "sessionInfo": {
    object (SessionInfo)
  },
  "payload": {
    object
  },

  // Union field transition can be only one of the following:
  "targetPage": string,
  "targetFlow": string
  // End of list of possible types for union field transition.
}
```

## post request
```curl -X POST -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "x-goog-user-project: dialogflow-378918" -H "Content-Type: application/json; charset=utf-8" -d '{"queryInput": {"event": {"event": "custom-event"},"languageCode": "en"}, "queryParams": {"timeZone": "America/Los_Angeles"}}' "https://us-central1-dialogflow.googleapis.com/v3/projects/dialogflow-378918/locations/us-central1/agents/340fe3aa-6e96-4ac3-b61b-00c79bd55733/sessions/1ca764-0e7-a39-581-11093b511 :detectIntent"```

***

## post request

```curl -X POST -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "x-goog-user-project: dialogflow-378918" -H "Content-Type: application/json; charset=utf-8" -d '{"queryInput": {"event": {"event": "custom-event"},"languageCode": "en"}, "queryParams": {"timeZone": "America/Los_Angeles"}}' "https://us-central1-dialogflow.googleapis.com/v3/projects/dialogflow-378918/locations/us-central1/agents/340fe3aa-6e96-4ac3-b61b-00c79bd55733/sessions/1ca764-0e7-a39-581-11093b511 :detectIntent"```

## [Response Body](https://cloud.google.com/dialogflow/cx/docs/concept/webhook#webhook-response)

- [Docs](https://cloud.google.com/dialogflow/cx/docs/reference/rpc/google.cloud.dialogflow.cx.v3#webhookresponse)
- [fullfillment response](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3/Fulfillment#responsemessage)

```javascript
let jsonResponse = {
   fulfillment_response: {
     messages: [
       {
         text: {
           text: ["This is a sample response."]
         }
       }
     ]
   },
   sessionInfo: {
     parameters: {
          "sample-parameter": {
              value: "sample1"
          }
     }
   }
 };

 response.json(jsonResponse);
```

### custom Webhook with rich text and chips

```json
{
   "fulfillment_response":{
      "messages":[
         {

            "text":{
               :[
                  "Please select anyone"
               ]
            },
            "payload":{
               "richContent":[
                  [
                     {
                        "type":"chips",
                        "options":[
                           {
                              "text":"Chip 1",
                              "image":{
                                 "src":{
                                    "rawUrl":"https://example.com/images/logo.png"
                                 }
                              },
                              "link":"https://example.com"
                           },
                           {
                              "text":"Chip 2",
                              "image":{
                                 "src":{
                                    "rawUrl":"https://example.com/images/logo.png"
                                 }
                              },
                              "link":"https://example.com"
                           }
                        ]
                     }
                  ]
               ]
            }
         }
      ]
   }
}
```

### - rich text custom buttons
```json
{
  "richContent": [
    [
      {
        "type": "button",
        "icon": {
          "type": "chevron_right",
          "color": "#FF9800"
        },
        "text": "Button text",
        "link": "https://yoursite.org",
        "event": {
          "name": "",
          "languageCode": "en",
          "parameters": {}
        }
      }
    ]
  ]
}
```

### Custom Web Hooks
#### Resources
##### bot for front end calls i used
> projects/dialogflow-378918/locations/global/agents/069075ae-67c3-4223-88cc-137335336001 

##### bot for backend/function/cli calls i used
> projects/dialogflow-378918/locations/global/agents/6b645750-50d1-42bc-be58-cc8489cc2f24

##### format for detectintent with session id
``` projects/<Project ID>/locations/<Location ID>/agents/<AgentID>/sessions/<Session ID> ```

- ex.
```projects/dialogflow-378918/locations/global/agents/ab41f453-1740-49c5-b352-9f8017868355/sessions/dfMessenger-71737901```

 # [WELCOME intent/ Default start call intent](https://cloud.google.com/dialogflow/cx/docs/concept/intent#welcome)

- format
```projects/<PROJECT_ID>/locations/<LOCATION_ID>/agents/<AGENT_ID>/intents/00000000-0000-0000-0000-000000000000```

- ex.
```projects/dialogflow-378918/locations/global/agents/069075ae-67c3-4223-88cc-137335336001/intents/00000000-0000-0000-0000-000000000000```


***
#### CLI

##### [test in API Console](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3beta1/projects.locations.agents.sessions/detectIntent?hl=en&apix=true&apix_params=%7B%22session%22%3A%22projects%2Fdialogflow-378918%2Flocations%2Fglobal%2Fagents%2F6b645750-50d1-42bc-be58-cc8489cc2f24%2Fsessions%2Fthis_is_a_session_id_123456%22%2C%22resource%22%3A%7B%22queryInput%22%3A%7B%22intent%22%3A%7B%22intent%22%3A%22projects%2Fdialogflow-378918%2Flocations%2Fglobal%2Fagents%2F069075ae-67c3-4223-88cc-137335336001%2Fintents%2F00000000-0000-0000-0000-000000000000%22%7D%2C%22languageCode%22%3A%22en%22%7D%2C%22queryParams%22%3A%7B%22timeZone%22%3A%22America%2FLos_Angeles%22%7D%7D%7D)

- fyi
  > use [OAuthPlayground](https://developers.google.com/oauthplayground/)
  to get ACCESS TOKEN to test
    > > need access token to test, but can set up function to have 0Auth already but using a service account or your own

##### curl call , with body to trigger event
```shell
curl -m 70 -X POST <https://global-dialogflow.googleapis.com/v3/projects/dialogflow-378918/locations/global/agents/069075ae-67c3-4223-88cc-137335336001/sessions/this_is_a_session_id_123456:detectIntent> --header 'Authorization: Bearer ya29.a0Ael9sCM7Gfk0D95ta0FAr2CR_fMUk1mjyY9RHHOp-KR7xAMR5AjP1p9XNvFrkKhyPjrzfa_Il0YdOcNPCDhtCzLODrgzIEqXR_YyW_FkQWYm8VYTHA2jHD49UMuqyh1WBqdZUe3ukkbwKTpQiIHb2AVc8h4TaCgYKASASARMSFQF4udJh_4KVLgiUV5Gcufk4KcK_WQ0163' --header 'Accept: application/json' --header 'Content-Type: application/json'  --data '{"query_input":{"event":{"event":"initiate-bot-event"},"language_code":"en"},"queryParams":{"time_zone":"America/Los_Angeles"}}' --compressed
```

##### curl, call to trigger "WELCOME" event , or default start card

```shell
curl -m 70 -X POST <https://global-dialogflow.googleapis.com/v3/projects/dialogflow-378918/locations/global/agents/069075ae-67c3-4223-88cc-137335336001/sessions/this_is_a_session_id_123456:detectIntent> --header 'Authorization: Bearer ya29.a0Ael9sCM7Gfk0D95ta0FAr2CR_fMUk1mjyY9RHHOp-KR7xAMR5AjP1p9XNvFrkKhyPjrzfa_Il0YdOcNPCDhtCzLODrgzIEqXR_YyW_FkQWYm8VYTHA2jHD49UMuqyh1WBqdZUe3ukkbwKTpQiIHb2AVc8h4TaCgYKASASARMSFQF4udJh_4KVLgiUV5Gcufk4KcK_WQ0163' --header 'Accept: application/json' --header 'Content-Type: application/json' --data '{"queryInput":{"intent":{"intent":"projects/dialogflow-378918/locations/global/agents/069075ae-67c3-4223-88cc-137335336001/intents/00000000-0000-0000-0000-000000000000"},"languageCode":"en"},"queryParams":{"timeZone":"America/Los_Angeles"}}' --compressed
```



***

# Events
## [EventHandler](https://cloud.google.com/dialogflow/cx/docs/reference/rest/v3beta1/EventHandler?hl=en)
## [EventInput](https://cloud.google.com/dialogflow/es/docs/reference/rest/v2beta1/EventInput)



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

# Agent Responses
## [Custom Payload](https://developers.google.com/assistant/df-asdk/rich-responses)
## [DialogFlow CX Doc](https://cloud.google.com/dialogflow/cx/docs/concept/integration/dialogflow-messenger#suggestion_chip_response_type)


***

# Quick Notes/References

- [Prebuilt Agents](https://dialogflow.cloud.google.com/cx/projects/dialogflow-378918/locations/us-central1/agents/96cc3d6a-66e6-4fb2-a065-4b1132fd905a/prebuilt)
- [Console/Shell in Browser](https://shell.cloud.google.com/?hl=en_US&fromcloudshell=true&show=terminal)
- [Customizable chat Dialog and Facebook integration](https://cloud.google.com/dialogflow/cx/docs/concept/integration/dialogflow-messenger#suggestion_chip_response_type?utm_source=codelabs&utm_medium=et&utm_campaign=CDR_lee_aiml_leedialogflowlabs_cx_&utm_content=-)
- [internationalization (I18N)](https://cloud.google.com/dialogflow/cx/docs/concept/agent-multilingual)
  - [Language References](https://cloud.google.com/dialogflow/cx/docs/reference/language)
