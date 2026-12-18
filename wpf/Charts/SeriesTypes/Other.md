---
layout: post
title: Other Chart Types in WPF Charts | Syncfusion®
description: Other chart types in the WPF Chart provide specialized visualizations for representing unique data patterns and analytical scenarios.
platform: wpf
control: SfChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Other Types in WPF Charts

## Box and whisker chart

[`BoxAndWhiskerSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html) plots a combination of rectangle and lines to show the distribution of the dataset. The following code illustrates how to define the series in the chart.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries ItemsSource="{Binding BoxWhiskerData}"
    XBindingPath="Department"  
    YBindingPath="Age">
</chart:BoxAndWhiskerSeries>

{% endhighlight %}

{% highlight c# %}

BoxAndWhiskerSeries boxAndWhisker = new BoxAndWhiskerSeries();
boxAndWhisker.ItemsSource = new BoxWhiskerViewModel().BoxWhiskerData;
boxAndWhisker.XBindingPath = "Department";
boxAndWhisker.YBindingPath = "Age";

boxWhiskerChart.Series.Add(boxAndWhisker);

{% endhighlight %}

{% endtabs %}

![WPF Box and Whisker Chart](Series_images/wpf-box-and-whisker-chart.png)

N> By default, the `BoxPlotMode` property value is Exclusive.

N> You can refer to our [WPF Box and Whisker Chart](https://www.syncfusion.com/wpf-controls/charts/wpf-box-and-whisker-chart) feature tour page for its groundbreaking feature representations. You can also explore our [WPF Box and Whisker Chart example](https://github.com/syncfusion/wpf-demos/tree/master/chart/Views/Basic%20Charts/Box%20Plot) to know how to render and configure the box and whisker chart.

**Customize the series box mode**

The series box plotting mode can be changed by using the [`BoxPlotMode`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_BoxPlotMode) property of [`BoxAndWhiskerSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html). The plotting mode of the series can be calculated as follows:

* [`Exclusive`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by using the formula (N+1) * P (N count, P percentile), and the index value starts from 1 in the list.
* [`Inclusive`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by using the formula (N−1) * P (N count, P percentile), and the index value starts from 0 in the list.
* [`Normal`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by splitting the list and getting the median values.

**Normal**

The following code illustrates how to define the [`BoxPlotMode`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_BoxPlotMode) value as Normal.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries BoxPlotMode="Normal"></chart:BoxAndWhiskerSeries>

{% endhighlight %}

{% highlight c# %}

BoxAndWhiskerSeries boxAndWhisker = new BoxAndWhiskerSeries();
boxAndWhisker.BoxPlotMode = BoxPlotMode.Normal;

{% endhighlight %}

{% endtabs %}

![WPF Box and Whisker Chart with Normal Mode](Series_images/wpf-box-and-whisker-chart-normal-mode.png)

**Inclusive**

The following code illustrates how to define the [`BoxPlotMode`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_BoxPlotMode) value as Inclusive.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries BoxPlotMode="Inclusive"></chart:BoxAndWhiskerSeries>

{% endhighlight %}

{% highlight c# %}

BoxAndWhiskerSeries boxAndWhisker = new BoxAndWhiskerSeries();
boxAndWhisker.BoxPlotMode = BoxPlotMode.Inclusive;

{% endhighlight %}

{% endtabs %}

![WPF Box and Whisker Chart with Inclusive Mode](Series_images/wpf-box-and-whisker-chart-inclusive-mode.png)

**Show median**

The Median values of a given dataset are viewed by enabling the [`ShowMedian`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowMedian) property of [`BoxAndWhiskerSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html). The following code illustrates how to enable the [`ShowMedian`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowMedian) property.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries ShowMedian="True"></chart:BoxAndWhiskerSeries>

{% endhighlight %}

{% highlight c# %}

BoxAndWhiskerSeries boxAndWhisker = new BoxAndWhiskerSeries();
boxAndWhisker.ShowMedian = true;

{% endhighlight %}

{% endtabs %}

![WPF Box and Whisker Chart displays based on Median Value](Series_images/wpf-box-and-whisker-chart-median-value.png)

N> The median is calculated as follows:
* The middle number of data points is the median for an odd number of data points.
* The average of the middle two numbers is the median for an even number of data points.


### Outlier

The outlier is used to display the outlier point that lies either below the lower whisker or above the upper whisker line and it is an observation that is numerically distant from the rest of the data.

**Show outlier**

The outlier value in the box plot can be viewed by enabling the [`ShowOutlier`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowOutlier) property of [`BoxAndWhiskerSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html). By default, the [`ShowOutlier`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowOutlier) value is `true`. The following code demonstrates how to disable the [`ShowOutlier`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowOutlier) property.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries ShowOutlier="False"></chart:BoxAndWhiskerSeries>

{% endhighlight %}

{% highlight c# %}

BoxAndWhiskerSeries boxAndWhisker = new BoxAndWhiskerSeries();
boxAndWhisker.ShowOutlier = false;

{% endhighlight %}

{% endtabs %}

![Hide Outlier Symbol for Box and Whisker series in WPF Chart](Series_images/wpf-box-and-whisker-chart-without-outlier.png)

**Outlier template**

The default appearance of the outlier symbol can be customized by using the [`OutlierTemplate`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_OutlierTemplate) property of [`BoxAndWhiskerSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html). The following code illustrates how to customize the outlier symbol.

{% tabs %}

{% highlight xaml %}

<chart:BoxAndWhiskerSeries.OutlierTemplate>
    <DataTemplate>
        <Canvas>
            <Path 
                Stretch="Fill" 
                Height="10" 
                Width="10"  
                Fill="{Binding Interior}"
                Canvas.Left="{Binding RectX}" 
                Canvas.Top="{Binding RectY}"
                Data="F1 M 145.193,54.8249L 169.315,54.8249L 169.315,
                    78.9463L 145.193,78.9463L 145.193,103.074L 121.071,
                    103.074L 121.071,78.9463L 96.946,78.9463L 96.946,
                    54.8249L 121.071,54.8249L 121.071,
                    30.6983L 145.193,30.6983L 145.193,54.8249 Z"/>
        </Canvas>
    </DataTemplate>
</chart:BoxAndWhiskerSeries.OutlierTemplate>

{% endhighlight %}

{% endtabs %}

![ WPF Box and Whisker Chart with Outlier Symbol](Series_images/wpf-box-and-whisker-chart-with-outlier.png)

## Violin chart

[ViolinSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ViolinSeries.html) plots a violin-shaped density curve that represents the distribution of data values. It is similar to a [BoxAndWhiskerSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html) chart, but additionally visualizes the probability density of the data, making it easier to identify the distribution shape and data concentration.

The [SmoothingFactor](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ViolinSeries.html#Syncfusion_UI_Xaml_Charts_ViolinSeries_SmoothingFactor) property controls the smoothness of the violin outline. Higher values produce a smoother density curve, while lower values retain more detail from the underlying distribution. The default value of `SmoothingFactor`is 0.5. The valid range is 0.0 to 1.0.

The following code illustrates how to define the violin series in the chart.

{% tabs %}

{% highlight xaml %}

<chart:ViolinSeries ItemsSource="{Binding ViolinData}"
    XBindingPath="Department"
    YBindingPath="Age">
</chart:ViolinSeries>

{% endhighlight %}

{% highlight c# %}

ViolinSeries violin = new ViolinSeries();
violin.ItemsSource = new ViolinViewModel().ViolinData;
violin.XBindingPath = "Department";
violin.YBindingPath = "Age";

chart.Series.Add(violin);

{% endhighlight %}

{% endtabs %}

![WPF Violin Chart](Series_images/wpf-violin-chart.png)

### Configure the plot mode in a violin chart

The [BoxPlotMode](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_BoxPlotMode) property of [ViolinSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ViolinSeries.html) determines how quartile values are calculated and displayed in the box plot. The supported plot modes are as follows:

* [Exclusive](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by using the formula (N+1) * P (N count, P percentile), and the index value starts from 1 in the list.
* [Inclusive](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by using the formula (N−1) * P (N count, P percentile), and the index value starts from 0 in the list.
* [Normal](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxPlotMode.html) – The quartile values are calculated by splitting the list and getting the median values.

**Normal**

The following code illustrates how to define the [BoxPlotMode](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_BoxPlotMode) value as Normal.

{% tabs %}

{% highlight xaml %}

<chart:ViolinSeries BoxPlotMode="Normal"/>

{% endhighlight %}

{% highlight c# %}

ViolinSeries violin = new ViolinSeries();
violin.BoxPlotMode = BoxPlotMode.Normal;

{% endhighlight %}

{% endtabs %}

![WPF Violin Chart with Normal Mode](Series_images/wpf-violin-chart-normal-mode.png)

### Show median and outliers

The median represents the middle value in a dataset. It can be displayed by enabling the [ShowMedian](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowMedian) property of [ViolinSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ViolinSeries.html). By default, the [ShowMedian] property is set to `false`.

An outlier is a value that lies either below the lower whisker or above the upper whisker line. It is an observation that is numerically distant from the rest of the data. Outlier values can be displayed by enabling the [ShowOutlier](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowOutlier) property of [ViolinSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ViolinSeries.html). By default, the [ShowOutlier](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BoxAndWhiskerSeries.html#Syncfusion_UI_Xaml_Charts_BoxAndWhiskerSeries_ShowOutlier) value is `true`.

The following code example demonstrates how to display the median value and disable outlier points in the violin Series.

{% tabs %}

{% highlight xaml %}

<chart:ViolinSeries ShowOutlier="False" ShowMedian="True" />

{% endhighlight %}

{% highlight c# %}

ViolinSeries violin = new ViolinSeries();
violin.ShowOutlier = false;
violin.ShowMedian = true;

{% endhighlight %}

{% endtabs %}

![Hide Outlier Symbol and Median for Violin series in WPF Chart](Series_images/wpf-violin-chart-show-median-without-outlier.png)

## Waterfall chart

[`WaterfallSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html) clarifies the cumulative effect of a set of provided positive and negative values. The series is represented by a rectangle and a connector between the rectangles.

The following code illustrates how to use the series in the chart.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries 
    ItemsSource="{Binding RevenueDetails}"
    XBindingPath="Category"                      
    YBindingPath="Value">
</chart:WaterfallSeries>

{% endhighlight %}

{% highlight c# %}

WaterfallSeries waterfallSeries = new WaterfallSeries();
waterfallSeries.ItemsSource = new ViewModel().RevenueDetails;
waterfallSeries.XBindingPath = "Category";
waterfallSeries.YBindingPath = "Value";

chart.Series.Add(waterfallSeries);


{% endhighlight %}

{% endtabs %}

![WPF Waterfall Chart](Series_images/wpf-waterfall-chart.png)

**SummarySegmentPath and SummarySegmentBrush**

[`SummaryBindingPath`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_SummaryBindingPath) gets or sets the string value that indicates the sum of previous segments in the series.

The summary segment can be differentiated by applying the [`SummarySegmentBrush`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_SummarySegmentBrush) in the series.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries 
    ItemsSource="{Binding RevenueDetails}"
    XBindingPath="Category"
    YBindingPath="Value" Interior="Gray" 
    SummaryBindingPath="IsSummary"
    SummarySegmentBrush="RoyalBlue">
</chart:WaterfallSeries>

{% endhighlight %}

{% highlight c# %}

WaterfallSeries waterfallSeries = new WaterfallSeries();
waterfallSeries.ItemsSource = new ViewModel().RevenueDetails;
waterfallSeries.XBindingPath = "Category";
waterfallSeries.YBindingPath = "Value";
waterfallSeries.SummaryBindingPath = "IsSummary";
waterfallSeries.SummarySegmentBrush = new SolidColorBrush(Colors.RoyalBlue);

chart.Series.Add(waterfallSeries);

{% endhighlight %}

{% endtabs %}

![WPF Waterfall Chart with Summary Segment](Series_images/wpf-waterfall-chart-segment.png)

**Negative segment brush**

The appearance of the negative segment can be changed by using the [`NegativeSegmentBrush`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_NegativeSegmentBrush) property of the series.

The following code illustrates how to change the appearance of the negative segment.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries NegativeSegmentBrush="Red"></chart:WaterfallSeries>

{% endhighlight %}

{% highlight c# %}


WaterfallSeries waterfallSeries = new WaterfallSeries();
waterfallSeries.NegativeSegmentBrush = new SolidColorBrush(Colors.Red);

{% endhighlight %}

{% endtabs %}

![WPF Waterfall Chart displays Negative Segment](Series_images/wpf-waterfall-chart-negative-segment.png)

**AllowAutoSum**

The summary segment calculation can be changed by using the [`AllowAutoSum`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_AllowAutoSum) property. By default, the property is `true`. When disabling this property, it renders the segment by using the Y value of the provided ItemsSource collection.

The following code example illustrates how the AllowAutoSum property value can be set.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries 
    AllowAutoSum="False" 
    SummaryBindingPath="IsSummary" 
    SummarySegmentBrush="RoyalBlue">
</chart:WaterfallSeries>

{% endhighlight %}

{% highlight c# %}

WaterfallSeries waterfallSeries = new WaterfallSeries();
waterfallSeries.AllowAutoSum = true;
waterfallSeries.SummaryBindingPath = "IsSummary";
waterfallSeries.SummarySegmentBrush = new SolidColorBrush(Colors.RoyalBlue);

chart.Series.Add(waterfallSeries);

{% endhighlight %}

{% endtabs %}

![WPF Waterfall Chart with Summary Segments](Series_images/wpf-waterfall-chart-with-summary.png)

### Connector line

The connector line of the series can be enabled or disabled by using its [`ShowConnector`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_ShowConnector) line property. By default, the property value is `true`.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries ShowConnector="False"></chart:WaterfallSeries>

{% endhighlight %}

{% highlight c# %}

WaterfallSeries waterfallSeries = new WaterfallSeries();
waterfallSeries.ShowConnector = false;

{% endhighlight %}

{% endtabs %}

![WPF Waterfall Chart without Connector Line](Series_images/wpf-waterfall-chart-without-connector-line.png)

**Connector line customization**

The connector line can be customized by applying the [`ConnectorLineStyle`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.WaterfallSeries.html#Syncfusion_UI_Xaml_Charts_WaterfallSeries_ConnectorLineStyle) property of the series. The following code example illustrates how to apply a style for the connector line.

{% tabs %}

{% highlight xaml %}

<chart:WaterfallSeries.ConnectorLineStyle>
    <Style TargetType="Line">
        <Setter Property="Stroke" Value="Red"/>
        <Setter Property="StrokeDashArray" Value="1"/>
        <Setter Property="StrokeThickness" Value="2"/>
    </Style>
</chart:WaterfallSeries.ConnectorLineStyle>

{% endhighlight %}

{% highlight c# %}

Style style = new Style(typeof(Line));
style.Setters.Add(new Setter(Line.StrokeProperty, new SolidColorBrush(Colors.Red)));
style.Setters.Add(new Setter(Line.StrokeDashArrayProperty, new DoubleCollection() { 1 }));
style.Setters.Add(new Setter(Line.StrokeThicknessProperty, 2));

WaterfallSeries series = new WaterfallSeries();
series.ConnectorLineStyle = style;

{% endhighlight %}

{% endtabs %}

![Customizing Connector Line in WPF Waterfall Chart](Series_images/wpf-waterfall-chart-connector-line-customization.png)

N> You can explore our [WPF Waterfall Chart](https://www.syncfusion.com/wpf-controls/charts/wpf-waterfall-chart) feature tour page for its groundbreaking features. You can also explore our [WPF Waterfall Chart example](https://github.com/syncfusion/wpf-demos/tree/master/chart/Views/Basic%20Charts/Waterfall) to know how to represent time-dependent data, showing trends in data at equal intervals.
