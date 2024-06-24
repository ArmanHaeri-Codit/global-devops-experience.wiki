
# Challenge 5 - Step - by - Step

## Introduction

## Prerequisites
I created a Pull request that you need to accept. Simply accept it and it will give you the starting point of the solution.

## Getting the correct credentials for Open AI

To get a token from Azure OpenAI we use our own central proxy at https://openai.globoticket.com/event/2bbe-5922. You can go to it and authenticate with your GitHub Account. The 'Login in with GitHub' is on the top right. After registering you can scroll down and find the url and API token you can use to connect to our API: 
![Screenshot of the token and API](Images/OpenAIProxy.png) 

The you need to copy the API key and put this in the code space environment variable OPENAIKEY. This is done by creating a new repository secret in the settings of the repo as shown in the below image. 

![Screenshot of gitHub secrets management for repo](Images/image.png)

After saving the variable, you will see the following pop-up apear in your code space

![Screenshot re-apply settings](Images/image-popup.png)

make sure you click the reload and apply, so you have the secret in your working environment.
Don't worry, the reload will not lose any data, the codespace will restart and you have everything available as it was before the restart.

> Note: You can run the application from the command-line by typing:
`dotnet run eventImporter.csproj`
This will show you the output of the results in the console.


## Chunking the files
Because LLMs have a limited amount of tokens they can process, we need to ensure that the chunk of data we provide does not crete more tokens than can be processed by the model. As you could read in [Duncans Blogpost](https://roosma.dev/p/parsing-unstructured-data-with-semantic-kernel/) different models have different token limits. This is implemented in the `Chunk` method and is already implemented for you, so nothing to do there.

## Parsing the Chunks
This is done in the method `ParseEvent`
This is where you implement the Semantic Kernel implementation to take in the chunk and output the `CreateEventRequest` record.

We are going to use the Semantic Kernel function `GetChatMessageContentAsync`. This function requires a chat history that we need to provide and the settings and the kernel that we created.

The Kernel is provided to us in the creation of this class and is available as variable with the name `_kernel`.

We need to create the settings and for this we use the class `OpenAIPromptExecutionSettings` and initialize it with the enumeration of `ToolcallBehavior`and the value `AutoInvokeKernelFunctions`. this should look as follows:

``` c#
private async Task<CreateEventRequest> ParseEvent(string text)
{
     var settings = new OpenAIPromptExecutionSettings {ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions};
}
```
Next we call the `_chatCompletionService` with the function `GetChatMessageContentAsync`

 this looks as follows:
```c#
   var result = await _chatCompletionService.GetChatMessageContentAsync(history, settings, _kernel);
```

and finaly we parse the JSON string back to the return object and return it.

the function should now look like the following:
```c#
private async Task<CreateEventRequest> ParseEvent(string text)
{
        var settings = new OpenAIPromptExecutionSettings {ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions};
        var result = await _chatCompletionService.GetChatMessageContentAsync(history, settings, _kernel);

        var parsedResult = JsonSerializer.Deserialize<Event>(result.ToString());
        return parsedResult.AsEvent();
}
```
### Creating the chat history
Now we need to provide the value for the history that we pass into the `GetChatMessageContentAsync` function.

We are using chat history, because this is a way to provide a more deterministic result. We provide the LLM with the context of what interactions we had in the past. this gives enough context for the LLM to do the same thing over and over again, but now with different text.

The concept here is that we simulate a communication with the LLM, like we did with Copilot.

The big difference here is that we can also provide a so called System prompt to the LLM. This system prompt instructs the LLM what we expect it to do for us base don the input it will recieve.

the system prompt for this example, that has been validated and works, is the following:

```text
You are tasked with converting a user's description of a music event into a structured JSON format.
Only the description provided in the latest user input should be processed into the output. Ignore all previous interactions and outputs.
Follow this template:
{
    "Artist": {
        "Name": "extracted artist name",
        "Genre": "extracted genre, if available",
    },
    "Name": "extracted event name",
    "Venue": "extracted event location",
    "Date": "date in YYYY-MM-DD format",
    "Description": "concise event description",
    "Price": extracted price as integer converted to dollar
}
```
 We put this text into a string that we use to inititalize an object of type `ChatMessageContent`

Since we are using the " characters in the JSON output format, we need to escape this in the string we create.

The initialization looks as follwos:

```c#
new(AuthorRole.System,
    """
    You are tasked with converting a user's description of a music event into a structured JSON format.
    Only the description provided in the latest user input should be processed into the output. Ignore all previous interactions and outputs.
    Follow this template:
    {
        "Artist": {
            "Name": "extracted artist name",
            "Genre": "extracted genre, if available",
        },
        "Name": "extracted event name",
        "Venue": "extracted event location",
        "Date": "date in YYYY-MM-DD format",
        "Description": "concise event description",
        "Price": extracted price as integer converted to dollar
    }
    """)
```
You see we provide it the Role, System, which indicates it is the system prompt.

Next we provide it the text a user would have given in a conversation and we give this the Role, User. This looks as follows:

```c#
new(AuthorRole.User,
    $"""
     In the heart of the city's pulse, on the imminent 10th of September, 2024, amidst the hollowed grounds of Soldier Field under the mesmerizing guise of midnight, there unfolds an ethereal spectacle - 'Nightfall Nexus', an impeccable cosmic symphony crafted by none other than the celestial artisan, Earth Wind & Fire, for the privileged witnesses able to spare a sum of $121.
     """)
```
Now we are ging to give the reponse we tell the agent should have given us. This is a form of multi shot prompting, where you provide the answser to the first question yourself as an example. The LLM will use this and then will output subsequent requests based on the learnings from the previous interaction of a question and a response.

The reponse is also a `ChatMessageContent` object, and this time it is in the role of Agent. 

The full initialization of this conversation looks as follows:

```c#
var history = new ChatHistory
              {
                  new(AuthorRole.System,
                      """
                      You are tasked with converting a user's description of a music event into a structured JSON format.
                      Only the description provided in the latest user input should be processed into the output. Ignore all previous interactions and outputs.
                      Follow this template:
                      {
                          "Artist": {
                              "Name": "extracted artist name",
                              "Genre": "extracted genre, if available",
                          },
                          "Name": "extracted event name",
                          "Venue": "extracted event location",
                          "Date": "date in YYYY-MM-DD format",
                          "Description": "concise event description",
                          "Price": extracted price as integer converted to dollar
                      }
                      """),
                  new(AuthorRole.User,
                      $"""
                       In the heart of the city's pulse, on the imminent 10th of September, 2024, amidst the hollowed grounds of Soldier Field under the mesmerizing guise of midnight, there unfolds an ethereal spectacle - 'Nightfall Nexus', an impeccable cosmic symphony crafted by none other than the celestial artisan, Earth Wind & Fire, for the privileged witnesses able to spare a sum of $121.
                       """),
                  new(AuthorRole.Assistant,
                      $$"""
                        {
                            "Artist": {
                                "Name": "Earth Wind & Fire",
                                "Genre": null
                            },
                            "Name": "Nightfall Nexus",
                            "Venue": "Soldier Field",
                            "Date": "2024-09-10",
                            "Description": "an impeccable cosmic symphony crafted by none other than the celestial artisan, Earth Wind & Fire",
                            "Price": 121
                        }
                        """),
                  new(AuthorRole.User,
                      $"""
                       {text}
                       """)
              };
```
You see here that the last step is to create a ChatMessageContent object that now contains the text that we are providing, which is the chunk we got as input of the function.


## If Time Permits: Fixing the PlugIn
The code now uses a PlugIn that gets called automaticaly by the Kernel, based on the fact that it gets events with a ticket price that is not in USD. In the prompt we specified we want the output to always contain the price in USD, and this is not somethign the LLM can provide. The value of the USD is volatile and needs to be requested from some location that knows the conversion ratio.

The class `CurrencyPlugin` contains the the standard way to create plugins. Wat we need to do is provide the Kernel with enough information that it knows it can call this function to get the USD value of another value it specifies and the ISO code for that curency. this gives enough information to the Semantic Kernel to invoke the function the moment it needs to convert a valuta to USD.

You can see the current implementation contains the following:
```c#
  private class CurrencyPlugin
  {
      [KernelFunction,
       Description("Currency amount and returns a random amount in USD")]
      [return:Description("A dollar equivalent of the provided currency amount")]
      public static int ConvertToDollar([Description("The ISO 4217 currency code")] string currencyCode,
                                            [Description("The amount of money to convert")]
                                            decimal amount)
      {
          return 100;
      }
  }
```
Now you can implement a function that would take this currency symbol and look up the exchange rate e.g. based on USD, so you can convert the amount with the exchange rate. You can use e.g. a public service for this. You can experiment with a service like: https://freecurrencyapi.com/
>note: they have their API pretty well documented over here: https://github.com/everapihq/freecurrencyapi-dotnet


You can also ask Copilot chat how you can implement a call to such an API by using e.g. the following prompt in Copilot chat while you are with the cursor in the fucntion:
```text
call freecurrencyapi.com to convert the incoming currency code and amount into the right USD amount.
```
# Fixing the problem of copy/paste in the application for Shirley

We need to do a number of things to use smart paste

1. **Configure the OpenAI backend**
Configure API keys by adding a block similar to the following at the top level inside appsettings.Development.json:

```json
"SmartComponents": {
  "ApiKey": "your key here",
  "DeploymentName": "gpt-3.5-turbo",

  // Required for Azure OpenAI only. If you're using OpenAI, remove the following line.
  "Endpoint": "https://YOUR_ACCOUNT.openai.azure.com/"
}
```

In the frontend application there is a view with the name frontend/Views/EventCatalog/Edit.cshtml

In this file you can add a new component which is called smart paste. this is described by microsoft at this location: https://devblogs.microsoft.com/dotnet/introducing-dotnet-smart-components/

Add to the frontend.csproj the following package references:
```csharp
 <PackageReference Include="SmartComponents.AspNetCore" Version="0.1.0-preview10148" />
 <PackageReference Include="SmartComponents.Inference.OpenAI" Version="0.1.0-preview10148" />
```

in the file _ViewImports.cshtml add the follwoign line in the top:
```csharp
@addTagHelper *, SmartComponents.AspNetCore
```

in the file Edit.cshtml add the following line (Place it just above the submit button):
```csharp
<smart-paste-button>Smart paste</smart-paste-button>
```

For the Date make an adjustment so it know how to handle smart paste by adding an annotation
```csharp
     <input type="date" 
               data-smartpaste-description="A date in the format of YYYY-MM-dd if you can't find the year assume current year 2024"
               class="form-control" id="Date" asp-for="Date">
```

and do the same for the field Price
```c#
 <input type="text"
               data-smartpaste-description="Price of a single ticket as a integer value like: 45"
               class="form-control" id="Price" asp-for="Price" placeholder="Enter price">
```

finally make a change in the Program.cs file and add the following line:
```c#
builder.Services.AddSmartComponents()
       .WithInferenceBackend<OpenAIInferenceBackend>();
```

Maybe you can try if it works by using these sample emails

```
Hey!
Guess who's coming to perform next month? It's Joni Mitchell! I am so thrilled. The event's called Mirage Moments and it's promising to be an incredible night. It's happening at the Beijing National Stadium on the 26th of April, 2024. 
I can already picture how magical the stadium is going to look filled with twilight and timeless tunes. Joni's songs at such an iconic venue is just a dream come true. Her performance style melding with China's ethereal atmosphere will certainly create unforgettable moments.
The price though, is a cool 414! That's slightly pinching my pocket but when I think about the priceless memories of seeing Joni live, it feels worth it. 
I wonder if we could pull together a group to make it even more fun. Let me know your thoughts! It would be such a fantastic chance to escape our everyday life routines and dive into a music-filled night in the heart of Beijing.
Catch you later!

Hey!
I had to share this with you – our favorite violinist, Anne-Sophie Mutter, has a concert coming up! Honestly, I'm as giddy as a schoolgirl. Remember all those rainy afternoons we spent listening and swooning over her magic? Well, she's playing at the SSE Arena in Belfast on 15th June 2024. Yep, you read that right, it's three years away, but you know how her concerts sell out faster than one can blink. 
The event's named 'Twilight Tunes', rather mystical, don't you think? It does seem fitting, given she makes melodies that can only be described as otherworldly. The concert promises we'd be 'communing with cosmic rhythms', fancy phrase for saying we're gonna be left awestruck, I assume.
Anyway, the ticket's going for 217 bucks - a steal if you ask me. Should we take the plunge? Do think about it, but not for too long! 
Talk soon.
```


## Summary
- Added smart components to the edit form
- You touched on using semantic kernel to inccorporate the use of LLM's in your software to do tasks that normaly only humans can do or otherwise would cost insane amounts of work, since data is unstructured.
- You learned about the basic setup of Semantic Kernel and the way to incorporate LLM's in your software using this library
- You learned you can write plugins that get called when the LLM can not provide the right data or operation. You can write any function that can be called. 


