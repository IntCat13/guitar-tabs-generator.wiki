The library has 2 new data types used for generation.

**Tabs**

A data type containing information about the generated tablature.


**RequestConfig**

Has the following fields:
```public readonly List<ChatMessage> Messages;
 public readonly string Model;
 public readonly float Temperature;
 public readonly int MaxTokens;
 public readonly int N;
```

Has two constructors, the first allows you to create a configuration from a list of any messages, the other generates messages based on the request to generate tablature.
>Model and promts are required fields, and the others are set automatically if you ignore them.

A constructor with promts that creates messages independently:
```
    public RequestConfig(string positivePromt, string negativePromt, string model, float temperature = 0.5f, int maxTokens = 300, int n = 1)
    {
        string promt =
            "Create the tabs for the guitar, the structure should be as follows Time Signature, Tempo, Key, Tuning, Tile, Guitar Tabs. The tabs have to be " +
            positivePromt+ ". ";
        if(string.IsNullOrEmpty(negativePromt) == false)
            promt += "The tabs must not be " + negativePromt;

        Messages = new List<ChatMessage>
        {
            ChatMessage.FromSystem("You are a guitar tabs creator"),
            ChatMessage.FromUser(promt)
        };
        Model = model;
        Temperature = temperature;
        MaxTokens = maxTokens;
        N = n;
    }
```

Constructor with any messages:
```
    public RequestConfig(List<ChatMessage> messages, string model, float temperature = 0.5f, int maxTokens = 300, int n = 1)
    {
        Messages = messages;
        Model = model;
        Temperature = temperature;
        MaxTokens = maxTokens;
        N = n;
    }
```
