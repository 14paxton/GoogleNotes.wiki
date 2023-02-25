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