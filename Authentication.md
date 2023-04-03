# [Authentication](https://cloud.google.com/docs/authentication)
> [Use Cases](https://cloud.google.com/docs/authentication/use-cases)

## Finding the best way to authenticate took the longest

When you use client libraries, you use [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials) to authenticate. For information about setting up ADC, see [Provide credentials for Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc). For information about using ADC with client libraries, see [Authenticate using client libraries](https://cloud.google.com/docs/authentication/client-libraries).

        

 ADC searches for credentials in the following locations:

[GOOGLE_APPLICATION_CREDENTIALS environment variable](https://cloud.google.com/docs/authentication/application-default-credentials#GAC)

[User credentials set up with the Google Cloud CLI](https://cloud.google.com/docs/authentication/application-default-credentials#personal)

[The attached service account, as provided by the metadata server](https://cloud.google.com/docs/authentication/application-default-credentials#attached-sa)



[Guide On Authenticating](https://cloud.google.com/docs/authentication)

## Types of authentication

Authentication is required to access most resources and applications. This documentation supports technical practitioners creating application code with one of the following goals:

[Authenticate to Google services and resources](https://cloud.google.com/docs/authentication/use-cases#google-apis)

[Authenticate to applications and functions hosted on Google Cloud services like Cloud Run and Cloud Functions](https://cloud.google.com/docs/authentication/use-cases#run-functions)

[Authenticate end users to the application](https://cloud.google.com/docs/authentication/use-cases#app-users)
It is possible to route and store logs elsewhere

[Triggers a function based on Cloud Logging entries.](https://cloud.google.com/functions/docs/samples/functions-log-stackdriver?hl=en#functions_log_stackdriver-java)

***

[Many Google Cloud Platform events are logged in Cloud Audit Logs. You can filter these logs and forward them to Pub/Sub topics using sinks. These Pub/Sub topics can then send notifications that trigger Cloud Functions. This allows you to create custom events from any Google Cloud Platform service that produces audit logs.](https://cloud.google.com/functions/docs/calling/logging)



> Route logs to new destinations with a Log Router and Sink



https://cloud.google.com/logging/docs/routing/overview#destinations

 

Sinks control how Cloud Logging routes logs. Using sinks, you can route some or all of your logs to [supported destinations](https://cloud.google.com/logging/docs/routing/overview#destinations). Some of the reasons that you might want to control how your logs are routed include the following 



example

https://cloud.google.com/functions/docs/samples/functions-log-stackdriver?hl=en#functions_log_stackdriver-java

 



 

## Supported destinations

You can use the Log Router to route certain logs to supported destinations in any Cloud project. Logging supports the following sink destinations:

Cloud Logging log buckets: Provides storage in Cloud Logging. A [log bucket](https://cloud.google.com/logging/docs/routing/overview#buckets) can store logs ingested by multiple Google Cloud projects. You specify the data retention period, the data storage location, and the [log-views](https://cloud.google.com/logging/docs/logs-views) on a log bucket. Log views let you control which logs in a log bucket that a user can access. Log buckets are recommended storage when you want to troubleshoot your applications and services, or to analyze your log data. If you need to combine your Cloud Logging data with other data sources, then you can store your logs in log buckets that are upgraded to use Log Analytics, and then link that bucket to BigQuery. For information about viewing logs, see [Query and view logs overview](https://cloud.google.com/logging/docs/log-analytics) and [View logs routed to Cloud Logging buckets](https://cloud.google.com/logging/docs/export/using_exported_logs).

Pub/Sub topics: Provides support for third-party integrations, such as [Splunk](https://cloud.google.com/architecture/exporting-stackdriver-logging-for-splunk), with Logging. Log entries are formatted into JSON and then delivered to a Pub/Sub topic. For information about viewing these logs, their organization, and how to configure a third-party integration, see [View logs routed to Pub/Sub](https://cloud.google.com/logging/docs/export/pubsub).

BigQuery datasets: Provides storage of log entries in BigQuery datasets. You can use big data analysis capabilities on the stored logs. If you need to combine your Cloud Logging data with other data sources, then you can route your logs to BigQuery. An alternative is to store your logs in log buckets that are upgraded to use Log Analytics and then linked to BigQuery. For information about viewing logs routed to BigQuery, see [View logs routed to BigQuery](https://cloud.google.com/logging/docs/export/bigquery).

Cloud Storage buckets: Provides inexpensive, long-term storage of log data in Cloud Storage. Log entries are stored as JSON files. For information about viewing these logs, how they are organized, and how late-arriving logs are handled, see [View logs routed to Cloud Storage](https://cloud.google.com/logging/docs/export/storage).


***

- [Guide on how to route logs to supported destinations](https://cloud.google.com/logging/docs/export/configure_export_v2)

## [ADC - Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials#GAC)

 ***



## [Google Identity](https://developers.google.com/identity)
## [Authorize With Service Account](https://developers.google.com/identity/protocols/oauth2/service-account)
***
## .NET
### [Authorize With Service Account .NET](https://developers.google.com/api-client-library/dotnet/guide/aaa_oauth#service-account)
### [.Net OAuth Client Libraries](https://developers.google.com/api-client-library/dotnet/guide/aaa_oauth)

***

## [Setting up OAuth2](https://support.google.com/cloud/answer/6158849)

***

## Examples
- https://github.com/LindaLawton/Daimto.GoogleApis.Templates/blob/master/src/DaimtoTools.GAV4AspNetMvc.ServiceAccount/SeviceAccount.cs
- https://github.com/LindaLawton/Google-Dotnet-Samples/blob/master/Samples/Google%20OAuth2%20API/v2/Oauth2Authentication.cs
- https://github.com/googlearchive/google-api-dotnet-client-samples/blob/master/Tasks.SimpleOAuth2/Program.cs