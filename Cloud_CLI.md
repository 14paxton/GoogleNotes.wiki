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

## [Service Account](https://cloud.google.com/iam/docs/creating-managing-service-account-keys#iam-service-account-keys-create-gcloud)
To open a terminal, click Terminal > New Terminal.

Create a service account to authenticate your API requests:

Execute the [gcloud iam service-accounts keys create](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/create) command to create service account keys.

Replace the following values:

KEY_FILE: The path to a new output file for the private key—for example, ~/sa-private-key.json.
SA_NAME: The name of the service account to create a key for.
PROJECT_ID: Your Google Cloud project ID.

```
gcloud iam service-accounts keys create KEY_FILE \
    --iam-account=SA_NAME@PROJECT_ID.iam.gserviceaccount.com
```

Output:

```
created key [e44da1202f82f8f4bdd9d92bc412d1d8a837fa83] of type [json] as
[/usr/home/username/KEY_FILE] for
[SA_NAME@PROJECT_ID.iam.gserviceaccount.com]
```

> The service account key file is now downloaded to your machine. After you download the key file, you cannot download it again.

> The downloaded key has the following format, where PRIVATE_KEY is the private portion of the public/private key pair:

```
{
  "type": "service_account",
  "project_id": "PROJECT_ID",
  "private_key_id": "KEY_ID",
  "private_key": "-----BEGIN PRIVATE KEY-----\nPRIVATE_KEY\n-----END PRIVATE KEY-----\n",
  "client_email": "SERVICE_ACCOUNT_EMAIL",
  "client_id": "CLIENT_ID",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://accounts.google.com/o/oauth2/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/SERVICE_ACCOUNT_EMAIL"
}

```

Make sure to store the key file securely, because it can be used to authenticate as your service account. You can move and rename this file however you would like.

You can use service account key files to [authenticate an application as a service account](https://cloud.google.com/docs/authentication/production).

#### or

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