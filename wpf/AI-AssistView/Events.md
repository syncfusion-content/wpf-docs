---
layout: post
title: Events in WPF AI AssistView | Syncfusion®
description: Events in WPF AI AssistView provide notifications for user interactions and AI response workflows, enabling customized behavior and event-driven functionality.
platform: wpf
control: AI AssistView
documentation: ug
---

# Events in WPF AI AssistView

## PromptRequest event

This event notifies users when a prompt is submitted in the control. It can be used to validate user input before processing or trigger custom actions based on the prompt content. The input message and its details are passed through the PromptRequestEventArgs. This argument provides the following details:

InputMessage : Represents the input message value of the AI AssistView.
Handled : Boolean value indicating whether the input message in the Messages collection has been handled by the event.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                            CurrentUser="{Binding CurrentUser}" 
                            Messages="{Binding Chats}" PromptRequest="AIAssistView_PromptRequest"/>

{% endhighlight %} 
{% highlight C# %}

SfAIAssistView sfAIAssistView = new SfAIAssistView();
sfAIAssistView.PromptRequest += AIAssistView_PromptRequest;

private void AIAssistView_PromptRequest(object sender, PromptRequestEventArgs e)
{
    IMessage message = e.InputMessage;
    bool result = e.Handled;
}

{% endhighlight %}
{% endtabs %}

## ModelChanging event

The `ModelChanging` event runs before the selected model changes. Use it to check the new model, or to keep the current one. The event arguments provide the following details:

**OldModel** : The model that is currently selected.
**NewModel** : The model the user chose.
**Cancel** : Set to `true` to keep the current model. The default is `false`.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ModelChanging="SfAIAssistView_ModelChanging"/>

{% endhighlight %}
{% highlight C# %}

private void SfAIAssistView_ModelChanging(object sender, ModelChangingEventArgs e)
{
    if (e.NewModel.DisplayName == "GPT-5 Nova")
    {
        e.Cancel = true;
    }
}

{% endhighlight %}
{% endtabs %}

## ModelChanged event

The `ModelChanged` event runs after the selected model changes. It does not run when a `ModelChanging` handler cancels the change. The event arguments provide the following details:

**OldModel** : The model that was selected before the change.
**NewModel** : The model that is now selected.
**Cause** : A `ModelChangeCause` value that explains the change. `Selection` means the user chose the model. `ModelListChanged` means the selected model was removed or became unavailable, so the control chose a replacement. `ConversationSwitch` is kept for compatibility and is not raised.

{% tabs %}
{% highlight C# %}

sfAIAssistView.ModelChanged += SfAIAssistView_ModelChanged;

private void SfAIAssistView_ModelChanged(object sender, ModelChangedEventArgs e)
{
    if (e.Cause == ModelChangeCause.ModelListChanged)
    {
        // The selected model was removed. Tell the user which model is now active.
    }
}

{% endhighlight %}
{% endtabs %}

## ResponseDetailsOpened event

The `ResponseDetailsOpened` event runs after the response details popup opens. Use it to log which response the user inspected, or to refresh the metrics. The event arguments provide the following details:

Metrics : The `ResponseMetrics` object of the response whose popup opened.

{% tabs %}
{% highlight C# %}

sfAIAssistView.ResponseDetailsOpened += SfAIAssistView_ResponseDetailsOpened;

private void SfAIAssistView_ResponseDetailsOpened(object sender, ResponseDetailsOpenedEventArgs e)
{
    var metrics = e.Metrics;
    System.Diagnostics.Debug.WriteLine("Duration: " + metrics.Duration);
}

{% endhighlight %}
{% endtabs %}
