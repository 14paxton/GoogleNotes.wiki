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
($sys.func.GET_FIELD($session.params, phone-number) != null 
    OR $sys.func.GET_FIELD($session.params, last-4-ssn) != null) 
    AND $session.params.member-verified != true 
    AND $sys.func.GET_FIELD($session.params, security-code) = null
```

```  $sys.func.ADD( $sys.func.TO_NUMBER( $session.params.total-questions-resolved) ,  $sys.func.TO_NUMBER(  $session.params.resolved))" ```

- when using func in parameter value be cognizant of quotation marks, they need to be there
``` 
$sys.func.IF("$session.params.account-found = null OR $session.params.account-found = false" , null , true)
$sys.func.IF("($session.params.current-flow = null AND $session.params.current-route = null)" , null, {name : $session.params.current-flow , route : $session.params.current-route} )
$sys.func.IF("$session.params.current-flow = null" , null , "{name : $session.params.current-flow , route : $session.params.current-route}")
{name : $sys.func.TO_TEXT($session.params.current-flow) , route : $sys.func.TO_TEXT($session.params.current-route)}  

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

# Dialogflow CX Webhooks with Golang
<!-- TOC -->

- [GoogleDialogFlow](#googledialogflow)
- [Key Terms](#key-terms)
- [QUICK TID BITS](#quick-tid-bits)
- [API Docs C# Client](#api-docs-c-client)
- [Intents](#intents)
- [Parameters](#parameters)
  - [Presets](#presets)
- [GitHub](#github)
  - [Create Repo](#create-repo)
- [Webhooks](#webhooks)
  - [Request](#request)
  - [dialog flow  simple request body](#dialog-flow--simple-request-body)
  - [Response Body](#response-body)
  - [post request](#post-request)
  - [post request](#post-request-1)
  - [Response Body](#response-body-1)
    - [custom Webhook with rich text and chips](#custom-webhook-with-rich-text-and-chips)
- [Dialogflow CX Webhooks with Golang](#dialogflow-cx-webhooks-with-golang)
  - [Creating the Dialogflow CX Agent with the Console](#creating-the-dialogflow-cx-agent-with-the-console)
  - [Project Files](#project-files)
  - [Google Cloud function in golang](#google-cloud-function-in-golang)
  - [Deploying your Dialogflow CX Webhook](#deploying-your-dialogflow-cx-webhook)
  - [Dialogflow CX Console](#dialogflow-cx-console)
    - [Testing your Dialogflow CX Agent](#testing-your-dialogflow-cx-agent)
  - [Local](#local)
    - [Building the Dialoglfow CX Webhook](#building-the-dialoglfow-cx-webhook)
    - [Running the Dialogflow CX Webhook](#running-the-dialogflow-cx-webhook)
    - [Testing requests locally](#testing-requests-locally)
    - [Debugging the Dialogflow CX webhook](#debugging-the-dialogflow-cx-webhook)
  - [Hybrid](#hybrid)
    - [Port-forwarding requests directly from Dialogflow CX Console to your laptop](#port-forwarding-requests-directly-from-dialogflow-cx-console-to-your-laptop)
  - [Resources](#resources)
- [Events](#events)
  - [EventHandler](#eventhandler)
  - [EventInput](#eventinput)
- [Agent Handoff](#agent-handoff)
- [Agent Responses](#agent-responses)
  - [Custom Payload](#custom-payload)
  - [DialogFlow CX Doc](#dialogflow-cx-doc)
- [Quick Notes/References](#quick-notesreferences)

<!-- /TOC -->

The Google Cloud command line interface (gcloud CLI) is a tool for you to manage your Google Cloud serverless functions and related resources. [cxcli CLI](https://cxcli.xavidop.me/overview/install/) allows you to manage Dialogflow CX agents programmatically from the command line.
## Creating the Dialogflow CX Agent with the Console

For creating the Dialogflow CX Agent, you will need to go to the Dialogflow CX Console and create an agent. Once you have your agent created, you will see the design view:

![](20230328112616.png)

And that's it, with these steps you have created your first Dialogflow CX agent. You only have to deploy your local changes. We are going to explain it in the next steps.

## Project Files

These are the main files of the project:

```bash
├── cmd
│   └── main.go
├── function.go
├── go.mod
└── go.sum
```

- `cmd`: The folder that contains all we need to spin up a local server for debugging.
  - `main.go`: file that contains a `main()` method and runs a local server listening in port `8080`.
- `function.go`: the Google Cloud Function main entry point.
- `go.mod`: this file is core to the Golang ecosystem and is a basic part of understanding and working with golang.
- `go.sum`: this file lists down the checksum of direct and indirect dependency required along with the version

## Google Cloud function in golang

The Dialogflow CX SDK for Golang makes it easier for you to build highly engaging dialogflow CX conversations by allowing you to spend more time implementing features and less time writing boilerplate code.

You can find documentation, samples and helpful links in their official [GitHub repository](https://github.com/googleapis/google-cloud-go/tree/main/dialogflow/cx/apiv3)

The main Golang file in our Google Cloud Function project is `function.go` located in the root folder. This file contains all handlers.

The `HandleWebhookRequest` function is executed every time Dialogflow CX calls the webhook.

```go

// HandleWebhookRequest handles WebhookRequest and sends the WebhookResponse.
func HandleWebhookRequest(w http.ResponseWriter, r *http.Request) {
 var request cx.WebhookRequest
 var response cx.WebhookResponse
 var err error

 // Read input JSON
 body, err := ioutil.ReadAll(r.Body)
 if err != nil {
  handleError(w, err)
  return
 }

 unmarshal := protojson.UnmarshalOptions{
  AllowPartial:   true,
  DiscardUnknown: true,
 }

 // Unmarshal from the protobuf struct
 if err = unmarshal.Unmarshal(body, &request); err != nil {
  handleError(w, err)
  return
 }

 log.Printf("Request: %+v", request)

 // Execute the response
 response, err = webhookResponse(request)

 if err != nil {
  handleError(w, err)
  return
 }
 log.Printf("Response: %+v", response)

 marshal := protojson.MarshalOptions{
  AllowPartial: true,
 }

 // Marshal from the protobuf struct
 bytes, err := marshal.Marshal(&response)
 if err != nil {
  handleError(w, err)
  return
 }

 // Send response
 if _, err = w.Write(bytes); err != nil {
  handleError(w, err)
  return
 }

}

```

It is important to notice here that to have a better development experience, we are using `protobuf` structs from the Dialogflow CX SDK. This is why we are marshalling and unmarshalling using the `protojson` library.

## Deploying your Dialogflow CX Webhook

With the code ready to go, we need to deploy it on Google Cloud so it can be connected to the agent.

Before we continue, make sure that you have enabled the Cloud functions API enabled:

```bash
    gcloud services enable cloudfunctions.googleapis.com
```

Now we can deploy our webhook with gcloud CLI on the root folder:

```bash
    gcloud functions deploy my-agent-function --runtime go119 --trigger-http --entry-point HandleWebhookRequest
```

The public endpoint of this function is going to have this format:

```bash
    https://<region>-<project-id>.cloudfunctions.net/<function-name>
```

So imagine that we have deployed this function in `us-central1` and the project `test-cx-346408`, the URL will look like this:

```bash
    https://us-central1-test-cx-346408.cloudfunctions.net/my-agent-function
```

Now the code is ready to be tested on the Console!

## Dialogflow CX Console

### Testing your Dialogflow CX Agent

Once you have deployed your changes, you can go to your Dialogflow CX Agent on the console and create a Webhook:

![](20230328112731.png)

Once you have added your webhook in your agent, you can go to any flow and set it wherever you need. Then you just need to test it in the simulator!

![](20230328112744.png)

## Local

### Building the Dialoglfow CX Webhook

Inside `go.mod`, we will almost always find metadata specific to the project.
This metadata helps identify the project and acts as a baseline for users and contributors to get information about the project.

Here is how this file looks like:

```go

module dialogflow.cx/cloudfunction

go 1.16

require (
 cloud.google.com/go/dialogflow v1.26.0
 google.golang.org/protobuf v1.28.1
)

```

For downloading our Webhook dependencies, we can run the following command:

```bash

  go mod tidy

```

This command installs a package, and any packages that it depends on.
If the package has a go.sum file, the installation of dependencies will be driven by that.

To build the webhook just run:

```bash

    go build -o webhook .

```

### Running the Dialogflow CX Webhook

The `launch.json` file in `.vscode` folder has the configuration for Visual Studio Code which allow us to run our lambda locally:

```json

{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run function",
            "type": "go",
            "request": "launch",
            "mode": "debug",
            "program": "${workspaceFolder}/cmd/main.go",
            "env": {
                "ENV": "development"
            }
        }
    ]
}

```

This configuration file will execute the following command:

```bash

dlv dap --listen=127.0.0.1:52462 --log-dest=3 from /Users/xavierportillaedo/Documents/personal/repos/dialogflow-cx-webhook-go/cmd

```

For a new incoming request a new server is running listening in port `8080`.
From the data received on the server the request body is extracted, parsed into JSON and passed to the webhook invoker's serverless function handler.
The response from the lambda serverless function is parsed as Dialogflow CX protobuf format as specified [here](https://pkg.go.dev/cloud.google.com/go/dialogflow@v1.23.0/cx/apiv3beta1/cxpb)
The response is written onto the server and returned.

After configuring our launch.json file and understanding how the local debugger works, it is time to click on the play button:
![](20230328112901.png)

After executing it, you can send Dialogflow CX POST requests to <http://localhost:8080>.

### Testing requests locally

I'm sure you already know the famous tool called [Postman](https://www.postman.com/). REST APIs have become the new standard in providing a public and secure interface for your service. Though REST has become ubiquitous, it's not always easy to test. Postman, makes it easier to test and manage HTTP REST APIs. Postman gives us multiple features to import, test and share APIs, which will help you and your team be more productive in the long run.

After running your application you will have an endpoint available at <http://localhost:8080>. With Postman you can emulate any Dialogflow CX Request.

For example, you can test this Request:

```json

{
   "detectIntentResponseId":"dsfsdaf-c5c9-46ce-bf2c-935396c08926",
   "intentInfo":{
      "lastMatchedIntent":"projects/my-project-123/locations/us-central1/agents/sddadsa-576c-4bbb-bc27-34c276bfecd5/intents/00000000-0000-0000-0000-000000000000",
      "displayName":"Default Welcome Intent",
      "confidence":0.6684057
   },
   "pageInfo":{
      "currentPage":"projects/my-project-123/locations/us-central1/agents/sadasd-d5fc-4eb7-88fc-c25169027aee/flows/68f7790d-5c1f-4546-bb53-8d641f8288b4/pages/21939010-3336-450d-ae8b-0c9926aec791",
      "formInfo":{
         "parameterInfo":[
            {
               "displayName":"pokemon",
               "required":true,
               "state":"FILLED",
               "value":"pikachu"
            }
         ]
      }
   },
   "sessionInfo":{
      "session":"projects/my-project-123/locations/us-central1/agents/sadasd-d5fc-4eb7-88fc-c25169027aee/sessions/7fab78-aac-10e-989-d99313ca4",
      "parameters":{
         "pokemon":"pikachu"
      }
   },
   "fulfillmentInfo":{
      "tag":"test"
   },
   "text":"Hi!",
   "languageCode":"en"
}

```

The response from this example webhook is gonna be this one:

```json
{
  "fulfillmentResponse": {
    "messages": [
      {
        "text": {
          "text": [
            "hi from the webhook!"
          ]
        }
      }
    ],
    "mergeBehavior": "REPLACE"
  },
  "sessionInfo": {
    "parameters": {
      "key": "value"
    }
  }
}
```

### Debugging the Dialogflow CX webhook

Following the steps before, now you can set up breakpoints wherever you want inside all Golang files in order to debug your webhook:

![](20230328112842.png)

## Hybrid

### Port-forwarding requests directly from Dialogflow CX Console to your laptop

ngrok is a very cool, lightweight tool that creates a secure tunnel on your local machine along with a public URL you can use for browsing your local site or APIs.

When ngrok is running, it listens on the same port that you’re local web server is running on and proxies external requests to your local machine

From there, it’s a simple step to get it to listen to your web server. Say you’re running your local web server on port 8080. In a terminal, you’d type in: `ngrok http 8080`. This starts ngrok listening on port 8080 and creates the secure tunnel:

![image](img/tunnel.png)

So now you have to go to [Dialogflow CX console](https://dialogflow.cloud.google.com/cx/), go to your Agent > webhooks and add the https url generated above. Eg: <https://1179-46-25-42-125.eu.ngrok.io>.

Go to the Simulator tab in the Dialogflow CX Console and launch your agent.

The Dialogflow CX Console will send an HTTPS request to the ngrok endpoint (<https://1179-46-25-42-125.eu.ngrok.io>) which will route it to your webhook running on Web API server at <http://localhost:8080>.

## Resources

* [Official Dialogflow CX Golang SDK](https://github.com/googleapis/google-cloud-go/tree/main/dialogflow/cx/apiv3) - Official Dialogflow CX Golang SDK
- [Official Dialogflow CX Documentation](https://cloud.google.com/dialogflow/cx/docs) - Official Dialogflow CX Documentation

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
