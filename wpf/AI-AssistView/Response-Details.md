---
layout: post
title: Response Rendering in WPF AI AssistView | Syncfusion®
description: Learn how to display streaming and markdown-formatted AI responses in the Syncfusion® WPF AI AssistView control for a rich and interactive chat experience.
platform: wpf
control: AI AssistView
documentation: ug
---

# Streaming Response in WPF AI AssistView

By default, response content is rendered immediately. To stream and display response content in real time while it is being generated, set the `IsStreamingEnabled` property to true.

Two properties of `TextMessage` control streaming:

| Property | Description |
|----------|-------------|
| `IsStreamingEnabled` | Set it to `True` on a response to reveal its text step by step. The default is `False`, and the whole text appears at once. |
| `HasStreamingCompleted` | The control sets it to `True` when the last character is shown. Read it to know whether a response is still being revealed. |

{% tabs %}

{% highlight C# %}

 public class ViewModel : INotifyPropertyChanged
 {
    private async void GenerateMessages()
    {
        this.Chats.Add( new TextMessage { Author = CurrentUser, Text = "What is WPF?" } );        
        await Task.Delay(1000);
        this.Chats.Add( new TextMessage { 
            Author = new Author { Name = "Bot" }, 
            Text = "WPF is a user interface layer that contains modern controls and styles for building Windows apps.",
            IsStreamingEnabled = true
        });
    }
}

{% endhighlight %}
{% endtabs %}

![Streaming Response in WPF AI AssistView](aiassistview_images\wpf-aiassistview-streaming-response.gif)

## Markdown response

The control renders response text as markdown. Headings, lists, tables, code blocks, links, and task lists display with their formatting. Use markdown in your response text to format the answer.

The default response template uses the `SfMarkdownViewer` control. A response with plain text shows as plain text, with the same layout.

{% tabs %}
{% highlight c# %}

using System;
using System.Windows;
using Syncfusion.UI.Xaml.Chat;

namespace WPF_AssistView
{
    public class ViewModel
    {
        private async void GenerateMessages()
        {
            this.Chats.Add( new TextMessage { Author = CurrentUser, Text = "Syncfusion Products?" } );        
            await Task.Delay(1000);
            this.Chats.Add( new TextMessage { 
                Author = new Author { Name = "Bot" }, 
                Text = "## Syncfusion Products\n\n" +
                        "- **Comprehensive UI Frameworks**: Syncfusion provides over 1,900 UI components and frameworks for .NET MAUI, WinUI, WPF, WinForms, Blazor, ASP.NET Core, Angular, React, Vue, and Flutter, helping developers build modern cross-platform applications.\n" +
                        "- **Data Visualization and Reporting Solutions**: Syncfusion offers products such as **Bold BI** for business intelligence dashboards and **Bold Reports** for enterprise reporting, enabling organizations to analyze, visualize, and share data effectively.\n\n" +
                        "Visit [Syncfusion](https://www.syncfusion.com) for more updates.",
                IsStreamingEnabled = true
            });
        }
    }
}

{% endhighlight %}
{% endtabs %}

The response shows a heading, a bulleted list with bold labels, and a link.

![MarkDown Response in WPF AI AssistView](aiassistview_images/wpf-aiassistview-markdown-response.png)

### Code blocks

Wrap code in a fenced block, and name the language after the opening fence. The viewer shows the code in a monospace block and keeps the line breaks.

{% tabs %}
{% highlight c# %}

namespace WPF_AssistView
{
    public class ViewModel
    {
        private async void GenerateMessages()
        {
            this.Chats.Add( new TextMessage { Author = CurrentUser, Text = "ContextUsage" } );        
            await Task.Delay(1000);
            this.Chats.Add( new TextMessage { 
                Author = new Author { Name = "Bot" }, 
                Text = "Use `ContextUsage` to report token counts:\n\n" +
                        "```csharp\n" +
                        "aiAssistView.ContextUsage = new ContextUsage\n" +
                        "{\n" +
                        "    ContextWindowSize = 128000,\n" +
                        "    InputTokens = 4900\n" +
                        "};\n" +
                        "```",
                IsStreamingEnabled = true
            });
        }
    }
}

{% endhighlight %}
{% endtabs %}

Use single backticks for inline code, such as `Messages`.

### Customize markdown rendering

To render responses with your own layout, set [ViewTemplateSelector](https://help.syncfusion.com/wpf/ai-assistview/customization#viewtemplateselector). The template for response messages can host any control, including `SfMarkdownViewer`, with its own settings. The Customization page shows a complete example.
