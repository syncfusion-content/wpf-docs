---
layout: post
title: Conversation history in WPF AI AssistView | Syncfusion®
description: Learn how to display, navigate, and manage multiple conversations using conversation history in the Syncfusion® WPF AI AssistView control.
platform: wpf
control: SfAIAssistView
documentation: ug
---

# Conversation history in WPF AI AssistView

The `SfAIAssistView` supports conversation history for creating new chats, preserving previous conversations, and switching between archived conversations through a built-in navigation view.

## Show or hide the navigation view

The `ShowNavigationView` property controls the visibility of the conversation history navigation view. Its default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           ShowNavigationView="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" hl_lines="8" %}

using System.Windows;

namespace AIAssistViewHistoryWPF
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            aiAssistView.ShowNavigationView = true;
        }
    }
}

{% endhighlight %}
{% endtabs %}

The built-in hamburger button collapses or expands the navigation view when it is visible.

## Conversation history

The SfAIAssistView control provides a History feature that allows you to display the conversation history from interactions with real-time AI. To disable this feature, set the ShowNavigationView property to false.

### Binding data into conversation history

The SfAIAssistView control provides the `Conversations` property to manually set the conversation history items source. This source also updates at runtime when new requests are made in the conversation.

### Define the view model

Create a view model with an `ObservableCollection<AssistConversationItem>` and populate each conversation with its associated messages.

{% tabs %}
{% highlight c# tabtitle="AIAssistViewModel.cs" %}

using System;
using System.Collections.ObjectModel;
using Syncfusion.UI.Xaml.Chat;

namespace AIAssistViewHistoryWPF
{
    public class AIAssistViewModel
    {
        public ObservableCollection<object> Chats { get; set; }

        public Author CurrentUser { get; set; }

        public ObservableCollection<AssistConversationItem> Conversations { get; set; }

        public AIAssistViewModel()
        {
            CurrentUser = new Author() { Name = "User" };
            Chats = new ObservableCollection<object>();

            DateTime today = DateTime.Today;
            DateTime yesterday = today.Subtract(TimeSpan.FromDays(1));
            DateTime twoDaysAgo = today.Subtract(TimeSpan.FromDays(2));

            Conversations = new ObservableCollection<AssistConversationItem>()
            {
                CreateConversation(
                    "Scotland",
                    "Tell me about Scotland.",
                    "Scotland is known for its historic castles, landscapes, and cultural heritage.",
                    twoDaysAgo),

                CreateConversation(
                    "Coding practices",
                    "What are some good coding practices?",
                    "Use code reviews, unit testing, clear naming, and consistent coding standards.",
                    yesterday),

                CreateConversation(
                    "Syncfusion",
                    "What does Syncfusion provide?",
                    "Syncfusion provides UI controls and components for .NET applications.",
                    today)
            };
        }

        private AssistConversationItem CreateConversation(string title, string requestText, string responseText, DateTime dateTime)
        {
            return new AssistConversationItem()
            {
                Title = title,
                DateTime = dateTime,
                AssistItems = new ObservableCollection<object>()
                {
                    new TextMessage()
                    {
                        Text = requestText,
                        DateTime = dateTime,
                        Author = CurrentUser
                    },
                    new TextMessage()
                    {
                        Text = responseText,
                        DateTime = dateTime.AddMinutes(1),
                        Author = new Author() { Name = "Syncfusion AI" }
                    }
                }
            };
        }
    }
}

{% endhighlight %}
{% endtabs %}

### Bind conversations to SfAIAssistView

Set the window's data context and bind the `Conversations` property to display the archived conversations in the navigation view. Set `ShowNavigationView` to `True` because the navigation view is hidden by default.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" hl_lines="17 18 19 20" %}

<Window
    x:Class="AIAssistViewHistoryWPF.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:AIAssistViewHistoryWPF"
    xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
    Width="1000"
    Height="700">

    <Window.DataContext>
        <local:AIAssistViewModel />
    </Window.DataContext>

    <Grid Margin="20">
        <syncfusion:SfAIAssistView
            x:Name="aiAssistView"
            Messages="{Binding Chats}"
            CurrentUser="{Binding CurrentUser}"
            Conversations="{Binding Conversations}"
            ShowNavigationView="True"
            />
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

Selecting a conversation from the history replaces the current messages with the messages stored in its AssistItems collection. The built-in New Chat option starts a new conversation while preserving existing conversations that contain user requests in the conversation history.

![Conversation history in WPF AI AssistView](aiassistview_images/wpf_aiassistview_conversation_history.png)

## Customize the navigation header

The SfAIAssistView control provides the NavigationHeader property to set the header text for the navigation view. By default, this property is set to string.Empty.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           NavigationHeader="Sync AI Assist" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" hl_lines="8" %}

using System.Windows;

namespace AIAssistViewHistoryWPF
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            aiAssistView.NavigationHeader = "Sync AI Assist";
        }
    }
}

{% endhighlight %}
{% endtabs %}

![Navigation header in WPF AI AssistView](aiassistview_images/wpf_aiassistview_navigation_header.png)

## Conversation Actions Menu

Each conversation item shows a More option that opens a small menu with three actions:

* **Pin**: Pins the selected conversation so it appears at the top of the conversation list.
* **Rename**: Enables inline editing of the selected conversation title directly in the conversation list. The existing title is highlighted in an editable text box, allowing you to enter a new title and update the conversation name.
* **Archive**: Archives the selected conversation, removing it from the active conversation history without deleting it. The conversation can be accessed later from the archived conversations list.
* **Delete**: Removes the selected conversation from the conversation history and displays a notification popup at the bottom of the navigation panel with an Undo option to restore the deleted conversation.

![Conversation Actions in WPF AI AssistView](aiassistview_images/wpf-aiassistview-conversation-actions.png)

## Conversation Branching

Branching creates a new conversation from a response in the current conversation. Use it to explore another direction from a point in the chat without changing the original conversation.

Open the message actions menu (three dots) on a response and choose **Branch in new chat**. The control creates a conversation with the messages up to and including that response, then opens it. The original conversation keeps all of its messages.

The branch behaves as follows:

* The branch copies the history up to the selected response. Messages after that response are not copied.
* The branch title starts with the word "Branch", followed by a separator and the parent title. The parent title is the title of the conversation the branch came from.
* The branch point shows a "Continued from {parent title}" divider under the response. Selecting the link opens the original conversation. The link is disabled when the original conversation no longer exists.

Branching requires an active conversation, so it does nothing in a chat that has no conversation.

### Handle the new conversation

Branching raises `ConversationCreated` after the new conversation is added to `Conversations`. Use the event to save or log the branch.

{% tabs %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using System.Windows;
using Syncfusion.UI.Xaml.Chat;

namespace AIAssistViewHistoryWPF
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            aiAssistView.ShowNavigationView = true;
            aiAssistView.ConversationCreated += (s, e) =>
            {
                Debug.WriteLine($"Conversation created: {e.Conversation.Title} ({e.Cause})");
            };
        }
    }
}

{% endhighlight %}
{% endtabs %}

Branching does not add a public API member of its own. It uses the `Conversations` collection and the conversation events.

![Conversation Branching in WPF AI AssistView](aiassistview_images/wpf-aiassistview-conversation-branching.png)

## TemporaryChat

The `AllowTemporaryChat` property in SfAIAssistView allows users to start a temporary conversation that is not saved to chat history. Users can begin a Temporary Chat by clicking the eye-slash icon displayed in the header. This is useful for one-time queries, quick experiments.

When a Temporary Chat session is active, messages remain available only during the current session. Once the user leaves the chat or starts a different conversation, the temporary messages are discarded and are not added to the conversation history.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
    mc:Ignorable="d">
    <Grid x:Name="grid">
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   AllowTemporaryChat="True"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![Temporary Chat in WPF AI AssistView](aiassistview_images/wpf-aiassistview-temporarychat.png)
