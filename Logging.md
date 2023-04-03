# [Logging](https://cloud.google.com/logging/docs/)
  > [Logs Explorer](https://console.cloud.google.com/logs/query;query=resource.labels.project_id%3D%22your-project-name%22;timeRange=2023-01-04T14:14:48.965Z%2F2023-02-02T15:14:48.965Z;summaryFields=:false:32:beginning;cursorTimestamp=2023-02-02T15:14:48.964204Z?project=your-project-name)

  > [Logging Class Docs for List](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Logging.V2/latest/Google.Cloud.Logging.V2.LoggingServiceV2Client#Google_Cloud_Logging_V2_LoggingServiceV2Client_ListLogEntries_Google_Cloud_Logging_V2_ListLogEntriesRequest_Google_Api_Gax_Grpc_CallSettings_)

  > [Query Language Doc](https://cloud.google.com/logging/docs/view/logging-query-language)

  > [C# GitHub Google.Cloud.Logging.V2](https://github.com/googleapis/google-cloud-dotnet/tree/main/apis/Google.Cloud.Logging.V2)
 
  > [JSON return LogEntry](https://cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry)

*** 

## Querying
### [By Time](https://cloud.google.com/logging/docs/view/logging-query-language#search_by_time)

In the interface, you can set specific limits on the date and time of log entries to show. For example, if you add the following conditions to your query, the preview displays exactly the log entries in the indicated 30-minute period and you won't be able to scroll outside of that date range:

timestamp >= "2016-11-29T23:00:00Z" timestamp <= "2016-11-29T23:30:00Z"

When writing a query with a timestamp, you must use dates and times in the format shown above.

You can also search log entries using timestamp shortcuts. For example, you can enter a date with a comparison operator to get all log entries after a certain day:


timestamp > "2016-11-29"
Note: Logging interprets query expressions that use the YYYY-MM-DD format as YYYY-MM-DDT00:00:00Z.

***

## [CLI](https://cloud.google.com/sdk/gcloud/reference/logging)

### [READ LOGS](https://cloud.google.com/sdk/gcloud/reference/logging/read)


***

## STORAGE
### [Routing](https://cloud.google.com/logging/docs/routing/overview#destinations)

### [Data Buckets](https://cloud.google.com/logging/docs/buckets#api)


### [Trigger Functions](https://cloud.google.com/functions/docs/samples/functions-log-stackdriver?hl=en#functions_log_stackdriver-java)
***
## [API](APIs.md)

### [Entries List](https://cloud.google.com/logging/docs/reference/v2/rest/v2/entries/list?apix_params=%7B%22resource%22%3A%7B%22resourceNames%22%3A%5B%22projects%2Fyour-project-name%22%5D%2C%22filter%22%3A%22resource.type%3Dglobal%22%2C%22orderBy%22%3A%22timestamp%20desc%22%7D%7D)

***
## [Steps I took for Logging](https://cloud.google.com/logging/docs/write-query-log-entries-gcloud)
### **__<span style="color:red">1) installed cli via PowerShell</span>__**

```powershell
   (New-Object Net.WebClient).DownloadFile("https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe", "$env:Temp\GoogleCloudSDKInstaller.exe")

            & $env:Temp\GoogleCloudSDKInstaller.exe
    
```
### **__<span style="color:red"> 2) Set your default project so you don't have to supply the --project flag with each command:</span>__**

```powershell
gcloud config set project
your-project-name
```

### **__<span style="color:red"> 3) FYI</span>__**

```
Cloud SDK requires Python; supported versions are Python 3 (3.5 to 3.9). By default, the Windows version of Cloud SDK comes bundled with Python 3. To use Cloud SDK, your operating system must be able to run a supported version of Python.

The installer installs all necessary dependencies, including the needed Python version. While Cloud SDK installs and manages Python 3 by default, you can use an existing Python installation if necessary by unchecking the option to Install Bundled Python. See gcloud topic startup to learn how to use an existing Python installation.
```
- [Available SDKS](https://cloud.google.com/sdk/)

### **__<span style="color:red">4) in cli get logs </span>__**

```bash
gcloud gcloud logging read --freshness="50d"
```
> --freshness=FRESHNESS; default="1d"
>> Return entries that are not older than this value. Works only with DESC ordering and filters without a timestamp. See $ gcloud topic datetimes for information on duration formats.

### **__<span style="color:red">5) [Can test api calls and parameters with API explorer](https://cloud.google.com/logging/docs/reference/v2/rest/v2/entries/list?apix_params=%7B%22resource%22%3A%7B%22resourceNames%22%3A%5B%22projects%2Fyour-project-name%22%5D%2C%22filter%22%3A%22resource.type%3Dglobal%22%2C%22orderBy%22%3A%22timestamp%20desc%22%7D%7D) </span>__**


- [API Permissions List](https://cloud.google.com/logging/docs/access-control#api-permissions)
   
> use request body   
```json
   {
  "resourceNames": [
    "projects/your-project-name"
  ],
  "filter": "resource.type=global",
  "orderBy": "timestamp desc"
}
```
#### [Get Logging through API](https://cloud.google.com/logging/docs/api/enable-api#gcloud-cli)
- See if Logging API enabled
```bash
gcloud services list --project=your-project-name
```

### **__<span style="color:red"> 6) [AUTHENTICATED SERVICE ACCOUNT](https://cloud.google.com/sdk/docs/authorizing) </span>__**

```bash
   gcloud auth login --cred-file=C:\Users\bp01232023\source\repos\Wiki\GoogleDialogFlow.wiki\FilesOfInterest\your-project-name-e9d441de07b0.json
 ```
 or
 ```bash
 gcloud auth activate-service-account google-cli-service-account@your-project-name.iam.gserviceaccount.com --key-file=C:\Users\bp01232023\source\repos\Wiki\GoogleDialogFlow.wiki\FilesOfInterest\your-project-name-e9d441de07b0.json
 ```

- Enable API
```bash
gcloud services enable logging --project=your-project-name
```

- [List Log Entries API C# snippet](https://cloud.google.com/logging/docs/samples/logging-list-log-entries)