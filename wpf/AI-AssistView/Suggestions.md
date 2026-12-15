---
layout: post
title: Suggestions in WPF AI AssistView | Syncfusion®
description: The suggestions feature in WPF AI AssistView displays AI-driven recommendations, helping users quickly interact with and refine their prompts.
platform: wpf
control: AI AssistView
documentation: ug
---

# Suggestions in WPF AI AssistView

By using the [Suggestions](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html#Syncfusion_UI_Xaml_Chat_SfAIAssistView_Suggestions) property, the AssistView displays AI-driven suggestions in the bottom right corner, making it easy for users to quickly respond or choose from relevant options.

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
        <Grid.DataContext>
            <local:ViewModel/>
        </Grid.DataContext>
        <syncfusion:SfAIAssistView   CurrentUser="{Binding CurrentUser}"
                                   Suggestions="{Binding Suggestion}" 
                                   Messages="{Binding Chats}"/>
    </Grid>
</Window>

{% endhighlight %} 

{% highlight C# %}

 public class ViewModel : INotifyPropertyChanged
 {
     private ObservableCollection<object> chats;
     private Author currentUser;
     private IEnumerable<string> suggestion;

     public ViewModel()
     {
         this.Chats = new ObservableCollection<object>();          
         this.CurrentUser = new Author { Name="John"};
         Suggestion = new ObservableCollection<string>();
         this.GenerateMessages();
     }

     private async void GenerateMessages()
     {
         this.Chats.Add( new TextMessage { Author = CurrentUser, Text = "What is WPF?" } );        
         await Task.Delay(1000);
         this.Chats.Add( new TextMessage { Author = new Author { Name = "Bot" }, Text = "WPF is a user interface layer that contains modern controls and styles for building Windows apps." });
         Suggestion = new ObservableCollection<string> {"What is the future of WPF?", "What is XAML?", "What is the difference between WPF 2 and WPF 3?" };
     }

    
     public IEnumerable<string> Suggestion
     {
        get
        {
         return this.suggestion;
        }
        set
        {
         this.suggestion = value;
         RaisePropertyChanged("Suggestion");
        }
     }

     public ObservableCollection<object> Chats
     {
         get
         {
             return this.chats;
         }
         set
         {
             this.chats = value;
             RaisePropertyChanged("Messages");
         }
     }

     public Author CurrentUser
     {
         get
         {
             return this.currentUser;
         }
         set
         {
             this.currentUser = value;
             RaisePropertyChanged("CurrentUser");
         }
     }


     public void RaisePropertyChanged(string propName)
     {
         if (PropertyChanged != null)
         {
             PropertyChanged(this, new PropertyChangedEventArgs(propName));
         }
     }


     public event PropertyChangedEventHandler PropertyChanged;
  }

{% endhighlight %}
{% endtabs %}

## PromptSuggestions in WPF AI AssistView

The `PromptSuggestions` property shows prompt chips below the composer while the conversation is empty. Use these chips to give users starter questions. Selecting a chip sends its text as a prompt.

Set `PromptSuggestions` to any `IEnumerable`. If the source implements `INotifyCollectionChanged`, the chips update when the collection changes. The chips disappear once the conversation has a message.

When a user selects a chip, the control raises `PromptRequest` with the chip text as the prompt. The control does not add the prompt to `Messages`. Your handler adds the prompt and the response.

The sample below shows three starter prompts. The `PromptRequest` handler adds the user prompt and a scripted reply.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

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
                                   PromptRequest="Chat_PromptRequest" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# %}

public partial class MainWindow : Window
{
    private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
    private readonly Author user = new Author { Name = "You" };
    private readonly Author bot = new Author { Name = "Assistant" };

    public MainWindow()
    {
        InitializeComponent();

        chat.CurrentUser = user;
        chat.Messages = messages;
        chat.PromptSuggestions = new ObservableCollection<string>
        {
            "What is a context window?",
            "Summarize the WPF chat control.",
            "Give me three tips for writing clear prompts."
        };
    }

    private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;

        var prompt = (ITextMessage)e.InputMessage;
        messages.Add(new TextMessage { Author = user, DateTime = DateTime.Now, Text = prompt.Text });

        await Task.Delay(400);
        messages.Add(new TextMessage
        {
            Author = bot,
            DateTime = DateTime.Now,
            Text = "This sample uses scripted answers. Connect your AI service in the PromptRequest event."
        });
    }
}

{% endhighlight %}
{% endtabs %}

![PromptSuggestions in WPF AI AssistView control](aiassistview_images/wpf-aiassistview-promptsuggestion.png)

### Notes

* `PromptSuggestions` and `Suggestions` are separate. `Suggestions` shows chips above the composer. `PromptSuggestions` shows chips only while the conversation is empty.
* Set `e.Handled` to `true` to stop the control from using its default handling. The control does not add the prompt to `Messages` either way, so your handler must add it.