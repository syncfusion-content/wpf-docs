---
layout: post
title: Bubble and Scatter Chart in WPF Charts | Syncfusion®
description: Bubble and scatter series in the WPF Chart visualize relationships between data points using coordinates and variable-sized markers.
platform: wpf
control: SfChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Bubble and Scatter in WPF Charts

## Bubble Chart

[`BubbleSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#) is represented by closely packed circles, whose areas are proportional to the quantities. 

The size of the bubble series is relative proportional to the value bind with the series using [`Size`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#Syncfusion_UI_Xaml_Charts_BubbleSeries_Size)  property. You can set the constraints on this size using [`MinimumRadius`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#Syncfusion_UI_Xaml_Charts_BubbleSeries_MinimumRadius) and [`MaximumRadius`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#Syncfusion_UI_Xaml_Charts_BubbleSeries_MaximumRadius).

{% tabs %}

{% highlight xaml %}

<chart:BubbleSeries  
    ItemsSource="{Binding Fruits}"  
    XBindingPath="FruitName" 
    YBindingPath="People"   
    Size="Size" 
    MinimumRadius="5" 
    MaximumRadius="10"
    Interior="#BCBCBC">
</chart:BubbleSeries>

{% endhighlight %}

{% highlight c# %}

BubbleSeries series = new BubbleSeries()
{
    ItemsSource = new ViewModel().Fruits,
    XBindingPath = "FruitName",
    YBindingPath = "People",
    Size = "Size",
    MinimumRadius = 5,
    Interior = new SolidColorBrush(Color.FromRgb(0x4A, 0x4A, 0x4A))
};
chart.Series.Add(series);

{% endhighlight %}

{% endtabs %}

![WPF Bubble Chart](Series_images/wpf-bubble-chart.png)

N> You can refer to our [WPF Bubble Chart](https://www.syncfusion.com/wpf-controls/charts/wpf-bubble-chart) feature tour page for its groundbreaking feature representations. You can also explore our [WPF Bubble Chart example](https://github.com/syncfusion/wpf-demos/tree/master/chart/Views/Basic%20Charts/Bubble) to know how to render and configure the bubble chart.

**Show Zero Bubbles**

The zero size bubble segments can be enabled or disabled by using the [`ShowZeroBubbles`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#Syncfusion_UI_Xaml_Charts_BubbleSeries_ShowZeroBubbles) property. By default, the property value is True.
The following code illustrates how to set the value to the property.

{% tabs %}

{% highlight xaml %}

<chart:BubbleSeries ShowZeroBubbles="True"></chart:BubbleSeries>

{% endhighlight %}

{% highlight c# %}

BubbleSeries series = new BubbleSeries();
series.ShowZeroBubbles = true;

{% endhighlight %}

{% endtabs %}

![WPF Chart displays Zero Bubbles](Series_images/wpf-chart-zero-bubble.png)

The following code example and screenshots describes when [`ShowZeroBubbles`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BubbleSeries.html#Syncfusion_UI_Xaml_Charts_BubbleSeries_ShowZeroBubbles) value is false.

{% tabs %}

{% highlight xaml %}

<chart:BubbleSeries ShowZeroBubbles="False"></chart:BubbleSeries>

{% endhighlight %}

{% highlight c# %}

BubbleSeries series = new BubbleSeries();
series.ShowZeroBubbles = false;

{% endhighlight %}

{% endtabs %}

![WPF Chart without Zero Bubbles](Series_images/wpf-chart-without-zero-bubbles.png)

## Scatter Chart

[`ScatterSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ScatterSeries.html#) is similar to bubble series when each point being represented by an ellipse with equal size. This size can be defined by using [`ScatterHeight`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ScatterSeries.html#Syncfusion_UI_Xaml_Charts_ScatterSeries_ScatterHeight) and [`ScatterWidth`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ScatterSeries.html#Syncfusion_UI_Xaml_Charts_ScatterSeries_ScatterWidth) properties.

{% tabs %}

{% highlight xaml %}

<chart:ScatterSeries 
    Interior="#4A4A4A" 
    ScatterHeight="4" 
    ScatterWidth="4" 
    ItemsSource="{Binding Data}" 
    XBindingPath="Eruptions"
    YBindingPath="WaitingTime">
</chart:ScatterSeries>

{% endhighlight %}

{% highlight c# %}

ScatterSeries series = new ScatterSeries()
{
    ItemsSource = new ViewModel().Data,
    XBindingPath = "Eruptions",
    YBindingPath = "WaitingTime",
    ScatterHeight = 4,
    ScatterWidth = 4,
    Interior = new SolidColorBrush(Color.FromRgb(0x4A, 0x4A, 0x4A))
};
chart.Series.Add(series);

{% endhighlight %}

{% endtabs %}

![WPF Scatter Chart](Series_images/wpf-scatter-chart.png)

### Shape Type 

The [`ShapeType`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ScatterSeries.html#Syncfusion_UI_Xaml_Charts_ScatterSeries_ShapeType) property is used to change the rendering shape of the scatter series using the [`ChartSymbol`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSymbol.html) values. The available shapes are Cross, Diamond, Ellipse, Hexagon, InvertedTriangle, Pentagon, Plus, Square, Rectangle, and Triangle. The default value is Ellipse.

{% tabs %}

{% highlight xaml %}

<syncfusion:ScatterSeries 
    ItemsSource="{Binding Data}"
    XBindingPath="AdvertisingCost"
    YBindingPath="Sales"
    ShapeType="Triangle"
    ScatterWidth="20"
    ScatterHeight="20"   
    Interior="#4C80AF">
</syncfusion:ScatterSeries>

{% endhighlight %}

{% highlight c# %}

ScatterSeries scatterSeries = new ScatterSeries()
{
    ItemsSource = ViewModel().Data,
    XBindingPath = "AdvertisingCost",
    YBindingPath = "Sales",
    ShapeType = ShapeType.Triangle,
    ScatterWidth = 20,
    ScatterHeight = 20,
    Interior = new SolidColorBrush(Color.FromArgb("#4C80AF"))
};
chart.Series.Add(scatterSeries);

{% endhighlight %}

{% endtabs %}

![WPF Scatter Chart Shape Type](Series_images/wpf-scatter-shapetype.png)

## See also

* [`How to select multiple scatter data points with mouse drag in WPF Chart`](https://support.syncfusion.com/kb/article/14773/how-to-select-multiple-scatter-data-points-with-mouse-drag-in-wpf-chart)
* [`How to change the size of scatter series in WPF Chart (SfChart)`](https://support.syncfusion.com/kb/article/3774/how-to-change-the-size-of-scatter-series-in-wpf-chart-sfchart)
* [`How to set the Z-Index for a scatter series in a WPF Chart (SfChart)`](https://support.syncfusion.com/kb/article/3014/how-to-set-the-z-index-for-a-scatter-series-in-a-wpf-chart-sfchart)
