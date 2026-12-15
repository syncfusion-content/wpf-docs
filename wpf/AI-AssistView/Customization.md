---
layout: post
title: Customization in WPF AI AssistView | Syncfusion®
description: Learn how to customize the WPF AI AssistView using the BannerTemplate, EmptyView, EmptyViewTemplate,ViewTemplateSelector, and InputPlaceHolderText properties.
platform: wpf
control: AI AssistView
documentation: ug
---

# Customization in WPF AI AssistView

This section explains how to customize the [SfAIAssistView](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) control to suit your application's requirements. Use the available customization options to display a banner above the chat list, render rich content before the conversation starts, and customize the appearance of AI responses through a template selector.

## BannerTemplate

The `BannerTemplate` property of [SfAIAssistView](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) lets you define the UI shown above the chat list. It is useful for displaying a welcome message, brand identity, or any custom header content. The banner area can host any WPF element through a `DataTemplate`.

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
    <Grid>
        <syncfusion:SfAIAssistView x:Name="aiAssistView"
                                   CurrentUser="{Binding CurrentUser}"
                                   Messages="{Binding Chats}">
            <syncfusion:SfAIAssistView.BannerTemplate>
                <DataTemplate>
                    <StackPanel Orientation="Vertical"
                                VerticalAlignment="Bottom"
                                HorizontalAlignment="Center"
                                Margin="0,10,0,0">
                        <Viewbox Height="32" Width="32">
                            <Path Margin="4"
                                  Data="M12.7393 0.396994C12.6915 0.170186 12.4942 0.00592917 12.2625 0.000156701C12.0307 -0.00561577 11.8255 0.14861 11.7665 0.372759L11.6317 0.88471C11.4712 1.49477 10.9948 1.97121 10.3847 2.13174L9.87276 2.26646C9.66167 2.32201 9.51101 2.50807 9.50058 2.72609C9.49014 2.94412 9.62234 3.14371 9.82715 3.21917L10.5469 3.48434C11.0663 3.67572 11.4646 4.10158 11.6208 4.63266L11.7703 5.14108C11.8343 5.35877 12.0369 5.50605 12.2637 5.49981C12.4906 5.49358 12.6847 5.3354 12.7367 5.11453L12.8292 4.72158C12.9661 4.1398 13.3904 3.66811 13.9545 3.47067L14.6652 3.22193C14.8737 3.14895 15.0096 2.94777 14.9995 2.72708C14.9894 2.50639 14.8356 2.31851 14.6213 2.26493L14.1122 2.13768C13.4624 1.97521 12.9622 1.45598 12.8242 0.800453L12.7393 0.396994Z"
                                  Fill="Black"/>
                        </Viewbox>
                        <TextBlock Text="AI Assist"
                                   FontSize="20"
                                   HorizontalAlignment="Center"
                                   FontWeight="Bold"/>
                        <TextBlock Text="Your best AI Companion"
                                   HorizontalAlignment="Center"
                                   FontSize="16"/>
                    </StackPanel>
                </DataTemplate>
            </syncfusion:SfAIAssistView.BannerTemplate>
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![BannerTemplate feature in WPF AI AssistView control](aiassistview_images/wpf_aiassistview_bannertemplate.png)

## EmptyView and EmptyViewTemplate

By using the `EmptyView` and `EmptyViewTemplate` properties, the [SfAIAssistView](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) displays custom content (such as a welcome message, an image, or a call-to-action) when the conversation has no messages. This is useful for guiding the user before a chat begins.

The empty view is automatically shown when the `Messages` collection is empty and either `EmptyView` or `EmptyViewTemplate` is set. When a `BannerTemplate` is provided, the empty view is hidden and the banner is displayed instead.

### EmptyView

The `EmptyView` property accepts any object as its content, which is then displayed in the center of the AI AssistView when there are no messages.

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
    <Grid>
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   EmptyView="How can I help you?"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

### EmptyViewTemplate

The `EmptyViewTemplate` property allows you to customize the appearance of the empty view by specifying a `DataTemplate`. This is useful for displaying rich content, such as images, formatted text, or custom layouts, when no messages are available.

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
    <Grid>
        <syncfusion:SfAIAssistView x:Name="AiAssistView">
            <syncfusion:SfAIAssistView.EmptyViewTemplate>
                <DataTemplate>
                    <StackPanel
                        Orientation="Vertical"
                        VerticalAlignment="Center"
                        HorizontalAlignment="Center">
                        <TextBlock Text="Hi, How can I help you?" FontSize="20" HorizontalAlignment="Center" FontWeight="Bold" Foreground="{DynamicResource ContentForeground}"/>
                        <TextBlock Text="Ask anything to get started." HorizontalAlignment="Center" FontSize="16" Foreground="{DynamicResource ContentForeground}"/>
                    </StackPanel>
                </DataTemplate>
            </syncfusion:SfAIAssistView.EmptyViewTemplate>
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![EmptyViewTemplate feature in WPF AI AssistView control](aiassistview_images/wpf_aiassistview_emptyviewtemplate.png)

## ViewTemplateSelector

The `ViewTemplateSelector` property of [SfAIAssistView](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) lets you choose a different `DataTemplate` for each chat item based on its runtime information. This is helpful when you want to render messages differently — for example, by showing the bot's reply through a Markdown viewer while keeping the user's messages as plain text. Use a custom `DataTemplateSelector` to return the appropriate template for each message type.

### Create a custom DataTemplateSelector

Create a selector that derives from `DataTemplateSelector` and returns a `DataTemplate` for each message. In this example, bot replies (`TextMessage` items with `Author.Name == "Bot"`) are rendered through the Markdown viewer (`BotTemplate`), and user messages are rendered as plain text (`UserTemplate`).

{% tabs %}
{% highlight C# %}

using System.Windows;
using System.Windows.Controls;
using Syncfusion.UI.Xaml.Chat;

namespace GettingStarted
{
    public class ViewTemplateSelector : DataTemplateSelector
    {
        public DataTemplate UserTemplate { get; set; }
        public DataTemplate BotTemplate { get; set; }

        public override DataTemplate SelectTemplate(object item, DependencyObject container)
        {
            if (item is ITextMessage msg)
            {
                if (msg.Author?.Name == "Bot")
                    return BotTemplate ?? UserTemplate;
                return UserTemplate;
            }
            return null;
        }
    }
}

{% endhighlight %}
{% endtabs %}

### Create the ViewModel

Add a `ViewModel` that exposes `Chats` and `CurrentUser`, and populate it with a user `TextMessage` and a bot `TextMessage` whose `Text` contains Markdown formatting.

{% tabs %}
{% highlight C# %}

using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;

namespace GettingStarted
{
    public class ViewModel : INotifyPropertyChanged
    {
        public ObservableCollection<object> Chats { get; set; }
        public Author CurrentUser { get; set; }

        public ViewModel()
        {
            Chats = new ObservableCollection<object>();
            CurrentUser = new Author { Name = "John" };
            GenerateMessages();
        }

        private void GenerateMessages()
        {
            string goalSuggest = "How do I set daily goals in my work day?";
            string goalSolution = "To stay focused and productive, try these steps for setting daily goals:\n\n" +
                                  "- **Identify Priorities**: List the most important tasks based on deadlines or significance.\n" +
                                  "- **Break Down Tasks**: Split larger tasks into smaller, manageable steps.\n" +
                                  "- **Set SMART Goals**: Make sure goals are Specific, Measurable, Achievable, Relevant, and Time-bound.\n" +
                                  "- **Time Blocking**: Allocate specific times for each task to stay organized and on track.\n" +
                                  "Would you like more tips on any of these steps?";

            var user = new Author { Name = "John" };

            Chats.Add(new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now,
                Text = goalSuggest
            });

            Chats.Add(new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = goalSolution
            });
        }

        public event PropertyChangedEventHandler PropertyChanged;
        private void RaisePropertyChanged(string propertyName) =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

{% endhighlight %}
{% endtabs %}

### Define the templates and apply the selector

Define the `UserTemplate` and `BotTemplate` properties within the custom `ViewTemplateSelector`. In this example, the `BotTemplate` renders bot responses using the [SfMarkdownViewer](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Markdown.SfMarkdownViewer.html) control, allowing Markdown content to be displayed with rich formatting.

{% tabs %}
{% highlight xaml %}

<Window x:Class="GettingStarted.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.Chat;assembly=Syncfusion.SfChat.Wpf"
        xmlns:local="clr-namespace:GettingStarted"
        xmlns:markdown="clr-namespace:Syncfusion.UI.Xaml.Markdown;assembly=Syncfusion.SfMarkdownViewer.WPF"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
    <Grid x:Name="grid">
        <Grid.DataContext>
            <local:ViewModel/>
        </Grid.DataContext>
        <Grid.Resources>
            <local:ViewTemplateSelector x:Key="viewTemplateSelector">
                <local:ViewTemplateSelector.UserTemplate>
                    <DataTemplate>
                        <Border
                                CornerRadius="6"
                                Padding="10,6"
                                HorizontalAlignment="Right"
                                MaxWidth="380">
                            <TextBlock Text="{Binding Text}"
                                       TextWrapping="Wrap"
                                       Foreground="Black"
                                       FontSize="14"/>
                        </Border>
                    </DataTemplate>
                </local:ViewTemplateSelector.UserTemplate>

                <local:ViewTemplateSelector.BotTemplate>
                    <DataTemplate>
                        <markdown:SfMarkdownViewer
                            Source="{Binding Text}"
                            Height="150"/>
                    </DataTemplate>
                </local:ViewTemplateSelector.BotTemplate>
            </local:ViewTemplateSelector>
        </Grid.Resources>

        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   CurrentUser="{Binding CurrentUser}"
                                   Messages="{Binding Chats}"
                                   ViewTemplateSelector="{StaticResource viewTemplateSelector}"
                                   IsResponseToolbarVisible="True"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![ViewTemplateSelector feature in WPF AI AssistView control](aiassistview_images/wpf_aiassistview_viewtemplateselector.png)

## InputPlaceHolderText

The `InputPlaceholderText` property of [SfAIAssistView](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) allows you to define placeholder text that appears in the input box before the user types a message. This is useful for guiding users with a hint or prompt, such as “Type your question here…”.

When set, the placeholder text is displayed until the user enters content in the input field.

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
                                   InputPlaceholderText="Type your message here..."/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![InputPlaceHolderText feature in WPF AI AssistView control](aiassistview_images/wpf_aiassistview_inputplaceholdertext.png)

## ShowScrollToBottomButton and ScrollToBottomButtonTemplate

By using the ShowScrollToBottomButton, ScrollToBottomButtonTemplate, and CanAutoScrollToBottom properties, the SfAIAssistView provides an easy way for users to stay connected to the latest messages in a conversation. These properties help manage navigation within long chat threads by providing quick access to the newest message and controlling how the view responds when new messages arrive.

The scroll-to-bottom button is automatically displayed when the conversation is scrollable and the user is viewing messages away from the bottom. Selecting the button scrolls the view to the latest message. The button's appearance can be customized using a template, while automatic scrolling behavior for newly added messages can be controlled through a separate property.

### ShowScrollToBottomButton

The ShowScrollToBottomButton property determines whether the scroll-to-bottom button is available in the SfAIAssistView. When enabled, the control automatically manages the visibility of the button based on the current scroll position and conversation state.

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   ShowScrollToBottomButton="True"
                                   CanAutoScrollToBottom="True"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

### ScrollToBottomButtonTemplate

The ScrollToBottomButtonTemplate property allows you to customize the appearance of the scroll-to-bottom button by specifying a DataTemplate. This is useful for displaying custom icons, text, or layouts that match the visual style of your application while preserving the button's built-in functionality.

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   ShowScrollToBottomButton="True"
                                   CanAutoScrollToBottom="True">
            <syncfusion:SfAIAssistView.ScrollToBottomButtonTemplate>
                <DataTemplate>
                    <StackPanel Orientation="Horizontal" Margin="4,0">
                        <TextBlock Text="▼" FontSize="14" VerticalAlignment="Center"/>
                    </StackPanel>
                </DataTemplate>
            </syncfusion:SfAIAssistView.ScrollToBottomButtonTemplate>
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![Scroll-to-Bottom in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-scroll-to-bottom.jpg)

## Disclaimer Text

The disclaimer line sits below the input box. By using the `DisclaimerText` and `ShowDisclaimer` property, the SfAIAssistView displays a message below the composer area to provide additional information to users. This is useful for showing notices, guidance, or other contextual information while interacting with the AI AssistView.

Use these properties to change the line:

| Property | Type | Default | Description |
|---|---|---|---|
| `ShowDisclaimer` | `bool` | `true` | Shows or hides the disclaimer line. |
| `DisclaimerText` | `string` | `null` | Text of the disclaimer. When `null` or empty, the control shows the localized default. |

The default text is "Assistant can make mistakes. Check important info." Set `DisclaimerText` to replace it with text that fits your product, such as a notice about data handling. Set `ShowDisclaimer` to `false` to hide the line.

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   ShowDisclaimer="True"
                                   DisclaimerText="AI-generated content may be inaccurate. Please verify important information."/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![Disclaimer Text in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-disclaimer-text.png)

## IsComposerBottom 

The IsComposerBottom property of SfAIAssistView allows you to control the placement of the input composer. By default, the composer appears in the middle of the control when the conversation is empty. Setting this property to true keeps the composer at the bottom, regardless of whether messages are present.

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   IsComposerBottom="True"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![ComposerBottom in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-composer-bottom.png)

## File attachments

The attachment button sits at the leading edge of the composer. Set `ShowAttachmentButton` to `false` to hide it. The button is shown by default.

When a user selects the button, the control raises `AttachmentButtonClicked`. If your handler does not set `Handled` to `true`, the control opens a multi-select file dialog. Set `Handled` to `true` when you want to show your own picker.

When the user picks files, the control passes them to your code as a list of paths. Each file is wrapped in a `ChatAttachment`, which provides the name, size, and file type for display.

| Type | Member | Description |
|---|---|---|
| `ChatAttachment` | `FilePath` | Full path of the file. |
| `ChatAttachment` | `FileName` | File name shown in the composer. |
| `ChatAttachment` | `Size` | File size in bytes. |
| `ChatAttachment` | `DisplaySize` | File size as display text. |
| `ChatAttachment` | `FileType` | File extension in capitals, for example `DOCX`. Empty when the file has no extension. |
| `ChatAttachment` | `Description` | Text such as `DOCX · 18 KB`. |
| `AttachmentButtonClickedEventArgs` | `Handled` | Set to `true` to stop the default file dialog. |
| `FilesSelectedEventArgs` | `FilePaths` | Paths of the selected files. |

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   ShowAttachmentButton="True"
                                   AttachmentButtonClicked="Chat_AttachmentButtonClicked" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# %}

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void Chat_AttachmentButtonClicked(object sender, AttachmentButtonClickedEventArgs e)
    {
        // Keep the default file dialog: do nothing here.
        // To use your own picker, set e.Handled = true and call the
        // host's FilesSelected logic with the chosen paths.
    }
}

{% endhighlight %}
{% endtabs %}

The sample keeps the default dialog. Replace the comment with your own picker when you need a custom file selection.

![File Attachment in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-file-attachment.png)

## Edit request

A user can edit a prompt that they already sent. Double-click the prompt, or choose **Edit** under the prompt. Editing replaces the bubble with a text box and two buttons, **Cancel** and **Send**. Cancel keeps the original prompt. Send raises `PromptRequest` again for the same prompt, with the changed text.

The control handles the edit in these steps when you send:

1. It saves the text as a new version of the prompt. The first edit also keeps the original text.
2. It moves the older response aside.
3. It raises `PromptRequest` with the same prompt object.

When a prompt has more than one version, the prompt shows a version selector with previous and next buttons. Selecting a version shows its text and its response.

Editing applies only to the current user's prompts. Responses cannot be edited. The edit action appears only when `IsMessageEditable` is `true`, which is the default.

Your `PromptRequest` handler decides what happens after an edit. Send a new request to your AI service with the changed text, then add the response to `Messages`. The control moves the response under the edited prompt.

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
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   IsMessageEditable="True"
                                   PromptRequest="Chat_PromptRequest" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# %}

public partial class MainWindow : Window
{
    private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
    private readonly Author user = new Author { Name = "John" };
    private readonly Author bot = new Author { Name = "Bot" };

    public MainWindow()
    {
        InitializeComponent();

        AiAssistView.CurrentUser = user;
        AiAssistView.Messages = messages;

        messages.Add(CreateMessage("What is WPF?", user));
        messages.Add(CreateMessage("WPF is a user interface layer that contains modern controls and styles for building Windows apps.", bot));
    }

    private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;

        var message = e.InputMessage as ITextMessage;
        if (message == null || string.IsNullOrWhiteSpace(message.Text))
            return;

        messages.Add(CreateMessage(message.Text, user));

        AiAssistView.ShowTypingIndicator = true;
        await Task.Delay(400);
        AiAssistView.ShowTypingIndicator = false;

        messages.Add(CreateMessage("This sample uses scripted answers.", bot));
    }

    private TextMessage CreateMessage(string text, Author author)
    {
        return new TextMessage
        {
            Author = author,
            DateTime = DateTime.Now,
            Text = text
        };
    }
}

{% endhighlight %}
{% endtabs %}

![Edit request in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-editrequest.png)
