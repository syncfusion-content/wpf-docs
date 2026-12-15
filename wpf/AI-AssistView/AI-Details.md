---
layout: post
title: AI Details in WPF AI AssistView | Syncfusion®
description: Learn how to display, ContextUsageIndicator, ModelSelector, and ResponseDetails in the Syncfusion® WPF AI AssistView control.
platform: wpf
control: AI AssistView
documentation: ug
---

# AI modulation in WPF AI AssistView

The `SfAIAssistView` shows three AI-related controls in its composer and response area. The context usage indicator shows how much of the model's context window a conversation uses. The model selector lets users choose the model for the next request. The response details chip shows timing and token metrics for each response.

## ContextUsageIndicator

The Context Usage Indicator appears beside the send button and displays the number of tokens used in the conversation relative to the model's context window size. Clicking the indicator opens a popup showing input, cached input, and output token counts.

The `ShowContextWindowUsage` property controls the visibility of the indicator. It appears only when ShowContextWindowUsage is true, ContextUsage is not null, and ContextWindowSize is greater than zero. The `ContextUsage` property provides the token usage details, while `ContextUsageWarningThreshold` and `ContextUsageCriticalThreshold` define the usage percentages at which warning and critical states are displayed.

### Report usage from the host

The `ContextUsage` class exposes these properties. Each property raises `PropertyChanged`, so the indicator updates while a response streams.

| Member | Description |
|---|---|
| `InputTokens` | Tokens sent to the model in the current request. |
| `CachedInputTokens` | Input tokens served from the provider's cache. |
| `OutputTokens` | Tokens the model generated. |
| `ContextWindowSize` | Maximum tokens the model accepts. |
| `ModelName` | Name shown in the popup footer. |
| `IsEstimated` | Adds an "Estimated" note when the counts are not exact. |

Each conversation keeps its own usage. Opening another conversation shows that conversation's usage. A new chat starts at zero.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:GettingStarted"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
    mc:Ignorable="d">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowContextWindowUsage="True"
                                   ContextUsageWarningThreshold="80"
                                   ContextUsageCriticalThreshold="95"
                                   PromptRequest="Chat_PromptRequest" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight C# %}

public partial class MainWindow : Window
{
    private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

    // The numbers that the context usage indicator shows.
    private readonly ContextUsage contextUsage = new ContextUsage
    {
        ModelName = "Balanced",
        ContextWindowSize = 2000
    };

    public MainWindow()
    {
        this.InitializeComponent();

        chat.CurrentUser = new Author { Name = "John" };
        chat.Messages = chats;
        chat.ContextUsage = contextUsage;
    }

    private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;
        var message = e.InputMessage as ITextMessage;
        if (message == null || string.IsNullOrWhiteSpace(message.Text))
            return;
        chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });
        // Replace the next lines with a call to your AI service.
        chat.ShowTypingIndicator = true;
        await Task.Delay(1000);
        chat.ShowTypingIndicator = false;
        string reply = "The context window is the number of tokens that a model can read in one request. " +
                        "It holds your prompt, the earlier messages and the answer.";
        chats.Add(new TextMessage { Author = new Author { Name = "Bot" }, DateTime = DateTime.Now, Text = reply });
        // Add the tokens that your service reports for this request. The indicator updates by itself.
        contextUsage.InputTokens += 300;
        contextUsage.CachedInputTokens += 90;
        contextUsage.OutputTokens += 120;
    }
}

{% endhighlight %}
{% endtabs %}

![ContextUsageIndicator in WPF AI AssistView](aiassistview_images\wpf-aiassistview-contextusage-indicator.png)

## ModelSelector

The model selector sits in the composer footer. It shows the name of the selected model. Clicking it opens a list of models, and picking one sets the model for the next request.

The host fills the `Models` collection with `ModelSelectorItem` objects. The selector appears only when `ShowModelSelector` property is `true` and the collection has at least two models. The control does not include built-in models.

### Properties

| Property | Description |
|---|---|
| `Models` | Models the user can choose from. Add, remove, and item changes update the list at once. |
| `SelectedModel` | The model used for the next request. When models exist, the first available model is chosen. The selection applies to all conversations. |
| `ShowModelSelector` | Allows the selector to appear. |

### ModelSelectorItem properties

| Property | Description |
|---|---|
| `Id` | Unique identifier for the model. Used as the text when `DisplayName` is empty. |
| `DisplayName` | Name shown in the selector. |
| `Description` | Short text shown under the name. |
| `IsReasoningSupported` | Shows a "Reasoning" badge on the model. |
| `IsAvailable` | Set to `false` to show the model but block selection. |
| `UnavailableReason` | Text shown for an unavailable model. |
| `ContextWindowSize` | Context window size of the model. |

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:GettingStarted"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
    mc:Ignorable="d">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowModelSelector="True"
                                   PromptRequest="Chat_PromptRequest" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# %}

public partial class MainWindow : Window
{
    private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

    // The numbers that the context usage indicator shows.
    private readonly ContextUsage contextUsage = new ContextUsage
    {
        ContextWindowSize = 2000
    };

    public MainWindow()
    {
        this.InitializeComponent();
        var models = new ObservableCollection<ModelSelectorItem>
        {
            new ModelSelectorItem
            {
                Id = "fast-mini",
                DisplayName = "Fast Mini",
                Description = "Quick answers, small context window.",
                ContextWindowSize = 32000
            },
            new ModelSelectorItem
            {
                Id = "balanced",
                DisplayName = "Balanced",
                Description = "Good quality at moderate speed.",
                ContextWindowSize = 128000
            },
            new ModelSelectorItem
            {
                Id = "deep-reasoning",
                DisplayName = "Deep Reasoning",
                Description = "Slower, thinks before answering.",
                ContextWindowSize = 200000,
                IsReasoningSupported = true
            }
        };
        chat.CurrentUser = new Author { Name = "John" };
        chat.Messages = chats;
        chat.Models = models;
        chat.SelectedModel = models[1];
    }

    private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;
        var message = e.InputMessage as ITextMessage;
        if (message == null || string.IsNullOrWhiteSpace(message.Text))
            return;
        chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });
        // Replace the next lines with a call to your AI service.
        chat.ShowTypingIndicator = true;
        await Task.Delay(1000);
        chat.ShowTypingIndicator = false;
        string reply = "Hii! The responses in this sample are simulated. Connect an AI service to the PromptRequest event to generate actual AI responses.";
        chats.Add(new TextMessage { Author = new Author { Name = "Bot" }, DateTime = DateTime.Now, Text = reply });
        // Add the tokens that your service reports for this request. The indicator updates by itself.
        contextUsage.InputTokens += 300;
        contextUsage.CachedInputTokens += 90;
        contextUsage.OutputTokens += 120;
    }
}

{% endhighlight %}
{% endtabs %}

![ModelSelector in WPF AI AssistView](aiassistview_images\wpf-aiassistview-model-selector.png)

## ResponseDetails

The Response Details feature displays a chip below a completed response, showing the total response duration. Clicking the chip opens a popup containing response timing, token usage, model information, and completion time.

The chip appears only when the response has a ResponseMetrics object assigned to TextMessage.Metrics with a valid Duration value. The `IsResponseDetailsEnabled` property controls the visibility of the chip and is enabled by default. The `ResponseDetailsSections` property allows users to customize the information displayed in the popup by selecting specific sections. By default, all sections are displayed.

### ResponseMetrics properties

Set these values on each `TextMessage` before the response finishes.

| Property | Description |
|---|---|
| `Duration` | Total response time. Drives the chip text. |
| `TimeToFirstToken` | Time until the first token arrived. |
| `OutputTokensPerSecond` | Output speed. When `null`, the control derives it from `OutputTokens` and the duration. |
| `InputTokens` | Input tokens. |
| `CachedInputTokens` | Cached input tokens. |
| `OutputTokens` | Output tokens. |
| `ReasoningTokens` | Reasoning tokens. Shown only when set. |
| `IsUsageEstimated` | Marks the token counts as estimates. |
| `ModelId` | Model name shown in the popup footer. |
| `CompletedAt` | Completion time shown in the popup footer. |

A missing value shows as an em dash. A missing value does not show as zero.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:GettingStarted"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
    mc:Ignorable="d">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   IsResponseDetailsEnabled="True"
                                   ResponseDetailsSections="All"
                                   PromptRequest="Chat_PromptRequest" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# %}

public partial class MainWindow : Window
{
    private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

    public MainWindow()
    {
        this.InitializeComponent();
        chat.CurrentUser = new Author { Name = "John" };
        chat.Messages = chats;
    }

    private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;
        var message = e.InputMessage as ITextMessage;
        if (message == null || string.IsNullOrWhiteSpace(message.Text))
            return;
        chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });
        chat.ShowTypingIndicator = true;
        var clock = Stopwatch.StartNew();
        // Replace the next line with a call to your AI service.
        await Task.Delay(1800);
        clock.Stop();
        chat.ShowTypingIndicator = false;
        // Fill ResponseMetrics with the values that your service reports.
        // A value that you leave null is shown as a dash in the popup.
        var metrics = new ResponseMetrics
        {
            Duration = clock.Elapsed,
            TimeToFirstToken = TimeSpan.FromMilliseconds(540),
            InputTokens = 320,
            CachedInputTokens = 96,
            OutputTokens = 112,
            ReasoningTokens = 56,
            ModelId = "Balanced",
            CompletedAt = DateTimeOffset.Now
        };
        // The details chip appears on a response that has Metrics with a Duration.
        chats.Add(new TextMessage
        {
            Author = new Author { Name = "Bot" },
            DateTime = DateTime.Now,
            Text = "Select the details chip under this response to see its timing and token use.",
            ModelId = "balanced",
            Metrics = metrics
        });
    }
}

{% endhighlight %}
{% endtabs %}

![ResponseDetails in WPF AI AssistView](aiassistview_images\wpf-aiassistview-response-details.png)

