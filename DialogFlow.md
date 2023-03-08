# Key Terms
![Alt text](https://file%2B.vscode-resource.vscode-cdn.net/c%3A/Users/bp01232023/source/repos/GitHub/GoogleNotes.wiki/Capture.PNG?version%3D1678127684650)

# [API Docs C# Client](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Dialogflow.Cx.V3/latest)

# Intents
> A couple of things to look for:

- Note that as you enter your training phrase, Dialogflow CX will automatically annotate your entities. If it doesn't do so, you may need to 
    update your entity (by adding a synonym) or by manually annotating the training phrase yourself.
    Shorter training phrases: Dialogflow's NLU system can also work with shorter training phrases and we have provided a couple of examples 
    here.
- Over-training: Too many training phrases for an intent may cause over-training and a less desirable result. It is best practice to use 
  iterative and incremental testing and add in training phrases in the case that there isn't an intent matched.

# Quick Notes/References

- [Prebuilt Agents](https://dialogflow.cloud.google.com/cx/projects/dialogflow-378918/locations/us-central1/agents/96cc3d6a-66e6-4fb2-a065-4b1132fd905a/prebuilt)
- [Console/Shell in Browser](https://shell.cloud.google.com/?hl=en_US&fromcloudshell=true&show=terminal)
- [Customizable chat Dialog and Facebook integration](https://cloud.google.com/dialogflow/cx/docs/concept/integration/dialogflow-messenger#suggestion_chip_response_type?utm_source=codelabs&utm_medium=et&utm_campaign=CDR_lee_aiml_leedialogflowlabs_cx_&utm_content=-)
- [internationalization (I18N)](https://cloud.google.com/dialogflow/cx/docs/concept/agent-multilingual)
  - [Language References](https://cloud.google.com/dialogflow/cx/docs/reference/language)