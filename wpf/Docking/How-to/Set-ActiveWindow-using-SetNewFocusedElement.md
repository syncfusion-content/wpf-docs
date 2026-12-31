---
layout: post
title: How to set ActiveWindow in WPF Docking | Syncfusion®
description: Learn here how to set activewindow using setnewfocusedelement in Syncfusion® WPF Docking (DockingManager) control, its elements and more.
platform: wpf
control: DockingManager
documentation: ug
---

# How to set ActiveWindow in WPF Docking

This method is used to set the specified element as the active window and move the focus to it. The element parameter is of type FrameworkElement; therefore, any WPF control derived from FrameworkElement, such as Grid, UserControl, ContentControl, or DockingChild, can be passed to this method.

{% highlight xaml %}

DockingManager.SetNewFocusedElement(element);

{% endhighlight  %}

The following example demonstrates setting a ContentControl as the active window by using the SetNewFocusedElement method.

{% tabs %}

{% highlight xaml %}

<Grid>
    <syncfusion:DockingManager x:Name="dockingManager">
        <ContentControl x:Name="SolutionExplorer"
                        syncfusion:DockingManager.Header="Solution Explorer"
                        syncfusion:DockingManager.State="Dock"
                        syncfusion:DockingManager.DesiredWidthInDockedMode="250">
            <Button Height="30"
                    Width="200"
                    Content="Click to focus properties window"
                    Click="Button_Click"/>
        </ContentControl>
        <ContentControl x:Name="Properties"
                        syncfusion:DockingManager.Header="Properties"
                        syncfusion:DockingManager.State="Dock"
                        syncfusion:DockingManager.DesiredWidthInDockedMode="300"/>
    </syncfusion:DockingManager>
</Grid>

{% endhighlight %}

{% highlight c# %}

private void Button_Click(object sender, RoutedEventArgs e)
{
    DockingManager.SetNewFocusedElement(Properties);
}

{% endhighlight %}

{% endtabs %}