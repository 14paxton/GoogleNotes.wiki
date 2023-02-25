# [CLI](https://cloud.google.com/sdk/gcloud)
# [CheatSheet](https://cloud.google.com/sdk/docs/cheatsheet)
# [Properties](https://cloud.google.com/sdk/docs/properties)
# [Script Commands](https://cloud.google.com/sdk/docs/scripting-gcloud)
## [Automated Scripting](https://cloud.google.com/blog/products/management-tools/scripting-with-gcloud-a-beginners-guide-to-automating-gcp-tasks)
```gcloud init```

If you called gcloud auth login, this stores credentials in your user directory on your computer. You may want to delete these credentials by calling:

```gcloud auth revoke```

If you called gcloud auth application-default login, this stores credentials in your user directory on your computer. You may want to delete these credentials by calling:

```gcloud auth application-default revoke```


> To authenticate for REST command line calls, you use the gcloud CLI. The [gcloud auth login]
> (https://cloud.google.com/sdk/gcloud/reference/auth/login) command logs you in to gcloud with your user account, which should be done before > calling the API. The [gcloud auth print-access-token](https://cloud.google.com/sdk/gcloud/reference/auth/print-access-token) command is used > throughout the REST command line samples in this documentation to authenticate REST calls.

### Client library user account authentication
To authenticate for client library calls, you use the gcloud CLI. The [gcloud auth application-default login](https://cloud.google.com/sdk/gcloud/reference/auth/application-default/login) command logs you in to gcloud for application default credentials with your user account, which should be done before calling the API. The [gcloud auth application-default set-quota-project](https://cloud.google.com/sdk/gcloud/reference/auth/application-default/set-quota-project) command must be used to set your project for billing and quotas related to API calls. Normally, this is the same project used by your agent, and you supply the project ID for the project you created in steps above.

The ```GOOGLE_APPLICATION_CREDENTIALS``` environment variable must not be set in order for your application default credentials to be used by client libraries.

- To create application default credentials for your local environment:

```
gcloud auth application-default login
gcloud auth application-default set-quota-project PROJECT_ID
```

## [Authenticating](https://cloud.google.com/code/docs/vscode/client-libraries#setting_up_authentication)

## Service Account
To open a terminal, click Terminal > New Terminal.

Create a service account to authenticate your API requests:

```
gcloud iam service-accounts create \
dialogflowserviceaccount \
--project dialogflow-378918
```

Replace the following values:

SERVICE_ACCOUNT_ID: the service account ID
PROJECT_ID: the project ID
To find these IDs, in Google Cloud, click the Navigation menu at the top-left of the screen, hold your pointer over IAM & Admin and click Service Accounts.

The Email column shows the unique SERVICE_ACCOUNT_ID and PROJECT_ID for each of your service accounts in the following format:

SERVICE_ACCOUNT_ID@PROJECT_ID.iam.gserviceaccount.com

For example: A service account email address of my-service-account@my-project.iam.gserviceaccount.com has the following values:

SERVICE_ACCOUNT_ID: my-service-account
PROJECT_ID: my-project
Grant your service account the appropriate role. The following sample command grants the Cloud Translation API User role. To determine the role to grant, see the documentation for the Cloud API you're using.

```
gcloud projects \
add-iam-policy-binding \
dialogflow-378918 \
--member='serviceAccount:dialogflowserviceaccount@dialogflow-378918.iam.gserviceaccount.com' \
--role='roles/cloudtranslate.user'
```

Create a service account key:

```
gcloud iam service-accounts keys \
create key.json --iam-account \
dialogflowserviceaccount@dialogflow-378918.iam.gserviceaccount.com
```

Set the key as your default credentials:

```
export \
 GOOGLE_APPLICATION_CREDENTIALS=key.json

```

Optional: To permit users to [impersonate the service account](https://cloud.google.com/iam/docs/impersonating-service-accounts), run the ```gcloud iam service-accounts add-iam-policy-binding``` command to grant a user the Service Account User role (roles/iam.serviceAccountUser) on the service account:

```
gcloud iam service-accounts add-iam-policy-binding \
    dialogflowserviceaccount@dialogflow-378918.iam.gserviceaccount.com \
    --member="user:14paxton@gmail.com" \
    --role="roles/iam.serviceAccountUser"
Replace the following values:
```

> USER_EMAIL: the email address for the user