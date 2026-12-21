---
layout: post
title: Tooltip in WPF Charts | Syncfusion®
description: Tooltip in the WPF Chart displays detailed information about data points on hover, helping users analyze chart data effectively.
platform: wpf
control: SfChart
documentation: ug

appliesto: UI Component Suite, Chart SDK
---

# Tooltip in WPF Charts

The Tooltip feature allows you to display any information over a [`ChartSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeries.html#). It is used in conjunction with the pointer or at the data point position. It appears when the mouse hovers over any chart segment. It is set to display the metadata of the particular segment or data point.

## Define Tooltip

By default, a small box containing the data point's Y values is displayed as the Tooltip. The Y values vary depending on the [`ChartSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeries.html#). For example, a single Y value is usually displayed in the Column and [`BarSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BarSeries.html#). In the [`FinancialSeries`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.FinancialSeriesBase.html#), high, low, open, and close values are displayed in the Tooltip.

The tooltip will be visible if you enable the [`ShowTooltip`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeriesBase.html#Syncfusion_UI_Xaml_Charts_ChartSeriesBase_ShowTooltip) property as in the below code snippet.

{% tabs %}

{% highlight xaml %}

<syncfusion:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2010"/>

<syncfusion:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2011"/>         

{% endhighlight %}

{% highlight c# %}

ColumnSeries series1 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true
};

ColumnSeries series2 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2011",
    ShowTooltip = true
};

chart.Series.Add(series1);
chart.Series.Add(series2);

{% endhighlight %}

{% endtabs %}

![Tooltip support in WPF Chart](Interactive-Features_images/Interactive-Features_image1.png)

## Customizing tooltip using ChartTooltipBehavior

The [`ChartTooltipBehavior`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html) is commonly used for all series to customize the tooltip. For customizing the tooltip, you can create an instance of [`ChartTooltipBehavior`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html) and add it to the WPF Charts [`Behaviors`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.SfChart.html#Syncfusion_UI_Xaml_Charts_SfChart_Behaviors) collection.

The following properties are used to customize and configure the tooltip, which is available in the [`ChartTooltipBehavior`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html).

* [`EnableAnimation`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_EnableAnimation) - Used to enable the animation when showing the tooltip.
* [`Position`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Position) - Used to position the tooltip at the data point position or the cursor position.
* [`Style`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Style) - Used to customize the fill and stroke of the tooltip.
* [`LabelStyle`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_LabelStyle) - Used to customize the tooltip label.
* [`HorizontalOffset`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_HorizontalOffset) - Used to position the tooltip at a distance from the data point or cursor position horizontally.
* [`VerticalOffset`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_VerticalOffset) - Used to position the tooltip at a distance from the data point or cursor position vertically.
* [`HorizontalAlignment`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_HorizontalAlignment) - Used to align the tooltip label at left, right, and center of the data point position or cursor position horizontally.
* [`VerticalAlignment`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_VerticalAlignment) - Used to align the tooltip label at top, center, and bottom of the data point position or cursor position vertically.
* [`ShowDuration`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_ShowDuration) - Used to set the amount of time that the tooltip remains visible in milliseconds.
* [`InitialShowDelay`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_InitialShowDelay) - Used to set the delay in milliseconds to show the tooltip once the user interacts with the series.

{% tabs %}

{% highlight xml %}

<chart:SfChart.Behaviors>
    <chart:ChartTooltipBehavior/>                                                  
</chart:SfChart.Behaviors>

{% endhighlight %}

{% highlight c# %}

SfChart chart = new SfChart();

ChartTooltipBehavior behavior = new ChartTooltipBehavior();
chart.Behaviors.Add(behavior);

{% endhighlight %}

{% endtabs %}

### Positioning the tooltip

Tooltip can be positioned at the data point position or the cursor position using the [`Position`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Position) property. The `Auto` value will position the tooltip at the data point position, and the `Pointer` value will display the tooltip in conjunction with the mouse pointer itself when hovering the mouse inside any chart segment.

N> By default, the tooltip [`Position`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Position) is set to `Auto`.

The following code example explains positioning the tooltip at the `Pointer` position.

{% tabs %}

{% highlight xml %}

<chart:SfChart.Behaviors>
    <chart:ChartTooltipBehavior x:Name="chartTooltipBehavior" Position="Pointer"/>
</chart:SfChart.Behaviors>

{% endhighlight %}

{% highlight c# %}

SfChart chart = new SfChart();
// code omitted for brevity
ChartTooltipBehavior chartTooltipBehavior = new ChartTooltipBehavior();
chartTooltipBehavior.Position = TooltipPosition.Pointer;

chart.Behaviors.Add(chartTooltipBehavior);

{% endhighlight %}

{% endtabs %}

![Tooltip at pointer position in WPF Chart](Interactive-Features_images/Interactive-Features_image2.png)

### Customizing the tooltip background

The tooltip's fill and stroke color can be customized using the [`Style`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Style) property. To define a style for the tooltip background, specify the style of `TargetType` as `Path`.

The following code example explains applying the style for the tooltip.

{% tabs %}

{% highlight xml %}

<chart:SfChart.Resources>
    <Style TargetType="Path" x:Key="style">
        <Setter Property="Stroke" Value="Black"/>
        <Setter Property="Fill" Value="Gray"/>
    </Style>
</chart:SfChart.Resources>
<!-- code omitted for brevity -->
<chart:SfChart.Behaviors>
    <chart:ChartTooltipBehavior Style = "{StaticResource style}"/>
</chart:SfChart.Behaviors>

{% endhighlight %}

{% highlight c# %}

SfChart chart = new SfChart();

Style style = new Style(typeof(Path));
style.Setters.Add(new Setter(Path.StrokeProperty, new SolidColorBrush(Colors.Black)));
style.Setters.Add(new Setter(Path.FillProperty, new SolidColorBrush(Colors.Gray)));

// code omitted for brevity

ChartTooltipBehavior tooltipBehavior = new ChartTooltipBehavior();
tooltipBehavior.Style = style;

chart.Behaviors.Add(tooltipBehavior);
// code omitted for brevity

{% endhighlight %}

{% endtabs %}

![Tooltip background style customization in WPF Chart](Interactive-Features_images/Interactive-Features_image3.png)

### Customizing the tooltip label style

The tooltip label style can be customized using the [`LabelStyle`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html?tabs=tabid-1#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_LabelStyle) property. To define a style for the tooltip label, specify the style of `TargetType` as `TextBlock`.

The following code example explains applying the style for a tooltip label.

{% tabs %}

{% highlight xml %}

<chart:SfChart.Resources>
    <Style TargetType="TextBlock" x:Key="labelStyle">
        <Setter Property="FontSize" Value="14"/>
        <Setter Property="Foreground" Value="Red"/>
    </Style>
</chart:SfChart.Resources>
<!-- code omitted for brevity -->
<chart:SfChart.Behaviors>
    <chart:ChartTooltipBehavior LabelStyle = "{StaticResource labelStyle}"/>
</chart:SfChart.Behaviors>

{% endhighlight %}

{% highlight c# %}

SfChart chart = new SfChart();

Style labelStyle = new Style(typeof(TextBlock));
labelStyle.Setters.Add(new Setter(TextBlock.FontSizeProperty, 14d));
labelStyle.Setters.Add(new Setter(TextBlock.ForegroundProperty, new SolidColorBrush(Colors.Red)));
// code omitted for brevity
ChartTooltipBehavior tooltipBehavior = new ChartTooltipBehavior();
tooltipBehavior.LabelStyle = labelStyle;

chart.Behaviors.Add(tooltipBehavior);
// code omitted for brevity

{% endhighlight %}

{% endtabs %}

![Tooltip label style customization in WPF Chart](Interactive-Features_images/Interactive-Features_image4.png)

## Customizing tooltip using ChartTooltip attached properties

### Aligning the Tooltip

The tooltip can be aligned with respect to the cursor position using the [`HorizontalAlignment`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_HorizontalAlignment) and [`VerticalAlignment`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_VerticalAlignment) properties.

**HorizontalAlignment**

The following code example explains the positioning of the tooltip to the left of the cursor.

{% tabs %}

{% highlight xaml %}

<Chart:ColumnSeries
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2010"
    ShowTooltip="True"
    Chart:ChartTooltip.HorizontalAlignment="Left"/>

<Chart:ColumnSeries
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2011"
    ShowTooltip="True"
    Chart:ChartTooltip.HorizontalAlignment="Left"/>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series1 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true
};

ChartTooltip.SetHorizontalAlignment(series1, HorizontalAlignment.Left);

ColumnSeries series2 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2011",
    ShowTooltip = true
};

ChartTooltip.SetHorizontalAlignment(series2, HorizontalAlignment.Left);

chart.Series.Add(series1);
chart.Series.Add(series2);

{% endhighlight %}

{% endtabs %}

![Tooltip alignment support in WPF Chart](Interactive-Features_images/Interactive-Features_image5.png)

N> By default, the horizontal alignment is `Center` for the tooltip.

**VerticalAlignment**

The following code example explains the positioning of the tooltip to the bottom of the cursor.

{% tabs %}

{% highlight xaml %}

<Chart:ColumnSeries
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2010"
    ShowTooltip="True"
    Chart:ChartTooltip.VerticalAlignment="Bottom"/>

<Chart:ColumnSeries
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2011"
    ShowTooltip="True"
    Chart:ChartTooltip.VerticalAlignment="Bottom"/>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series1 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true
};

ChartTooltip.SetVerticalAlignment(series1, VerticalAlignment.Bottom);

ColumnSeries series2 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2011",
    ShowTooltip = true
};

ChartTooltip.SetVerticalAlignment(series2, VerticalAlignment.Bottom);

chart.Series.Add(series1);
chart.Series.Add(series2);

{% endhighlight %}

{% endtabs %}

![Tooltip alignment support in WPF Chart](Interactive-Features_images/Interactive-Features_image6.png)

**TooltipMargin**

You can also set the distance for the margin to be positioned from the cursor using the [`TooltipMargin`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_TooltipMargin) property as in the following code sample.

{% tabs %}

{% highlight xaml %}

<Chart:ColumnSeries
    Label="2010"
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    Interior="#777777"
    Chart:ChartTooltip.TooltipMargin="25"
    XBindingPath="Demand"
    YBindingPath="Year2010"/>

<Chart:ColumnSeries
    Label="2011"
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    Interior="#4A4A4A"
    Chart:ChartTooltip.TooltipMargin="25"
    XBindingPath="Demand"
    YBindingPath="Year2011"/>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series1 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x77, 0x77, 0x77)),
    Label = "2010"
};

ChartTooltip.SetTooltipMargin(series1, new Thickness(25));

ColumnSeries series2 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2011",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x4A, 0x4A, 0x4A)),
    Label = "2011"
};

ChartTooltip.SetTooltipMargin(series2, new Thickness(25));

chart.Series.Add(series1);
chart.Series.Add(series2);

{% endhighlight %}

{% endtabs %}

![Margin for tooltip in WPF Chart](Interactive-Features_images/Interactive-Features_image7.png)

N> By default, the VerticalAlignment of the Tooltip is `Top`.

**VerticalOffset and HorizontalOffset**

The tooltip can be positioned at a particular distance from the cursor horizontally using the [`HorizontalOffset`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_HorizontalOffset) property and vertically using the [`VerticalOffset`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_VerticalOffset) property.

{% tabs %}

{% highlight xaml %}

<Chart:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    Chart:ChartTooltip.HorizontalOffset="40"
    Chart:ChartTooltip.VerticalOffset="40"
    XBindingPath="Demand"
    YBindingPath="Year2010"/>

<Chart:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    Chart:ChartTooltip.HorizontalOffset="40"
    Chart:ChartTooltip.VerticalOffset="40"
    XBindingPath="Demand"
    YBindingPath="Year2011"/>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series1 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x77, 0x77, 0x77)),
    Label = "2010"
};

ChartTooltip.SetHorizontalOffset(series1, 40);
ChartTooltip.SetVerticalOffset(series1, 40);

ColumnSeries series2 = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2011",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x4A, 0x4A, 0x4A)),
    Label = "2011"
};

ChartTooltip.SetHorizontalOffset(series2, 40);
ChartTooltip.SetVerticalOffset(series2, 40);

chart.Series.Add(series1);
chart.Series.Add(series2);

{% endhighlight %}

{% endtabs %}

![VerticalOffset and HorizontalOffset support for tooltip in WPF Chart](Interactive-Features_images/Interactive-Features_image8.png)

### Tooltip duration

This property [`ShowDuration`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_ShowDuration) in [`ChartToolTip`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltip.html#) sets the duration time for the tooltip to be displayed in milliseconds.

The following code example demonstrates the duration of the tooltip set to 5 seconds.

{% tabs %}

{% highlight xml %}

<Chart:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    Interior="#777777"
    Chart:ChartTooltip.ShowDuration="5000"
    XBindingPath="Demand"
    YBindingPath="Year2010">
</Chart:ColumnSeries>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x77, 0x77, 0x77)),
    Label = "2010"
};

ChartTooltip.SetShowDuration(series, 5000);

chart.Series.Add(series);

{% endhighlight %}

{% endtabs %}

N> By default, the tooltip will be displayed for 1000 milliseconds.

**Show delay**

The tooltip also has support to delay the time to display by setting the [`SetInitialShowDelay`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltip.html#Syncfusion_UI_Xaml_Charts_ChartTooltip_SetInitialShowDelay_System_Windows_DependencyObject_System_Int32_) property in milliseconds.

The following code example demonstrates that the tooltip will be delayed for 1 second before display.

{% tabs %}

{% highlight xml %}

<Chart:ColumnSeries 
    Label="2010" 
    ShowTooltip="True"  
    Chart:ChartTooltip.InitialShowDelay="1000"                                          
    ItemsSource="{Binding Demands}" 
    Interior="#777777"                                     
    XBindingPath="Demand"  
    YBindingPath="Year2010"/>                               

{% endhighlight %}

{% highlight c# %}

ColumnSeries series = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x77, 0x77, 0x77)),
    Label = "2010"
};

ChartTooltip.SetInitialShowDelay(series, 1000);

chart.Series.Add(series);

{% endhighlight %}

{% endtabs %}

### Animation for Tooltip

You can also provide animation effects for the tooltip by setting the [`EnableAnimation`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_EnableAnimation) property to `true` as shown in the following code snippet.

{% tabs %}

{% highlight xml %}

<Chart:ColumnSeries 
    Label="2010" 
    ShowTooltip="True"  
    Chart:ChartTooltip.EnableAnimation="True"                                          
    ItemsSource="{Binding Demands}" 
    Interior="#777777"                                     
    XBindingPath="Demand"  
    YBindingPath="Year2010"/>

{% endhighlight %}

{% highlight c# %}

ColumnSeries series = new ColumnSeries()
{
    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    ShowTooltip = true,
    Interior = new SolidColorBrush(Color.FromRgb(0x77, 0x77, 0x77)),
    Label = "2010"
};

ChartTooltip.SetEnableAnimation(series, true);

chart.Series.Add(series);

{% endhighlight %}

{% endtabs %}

## Customizing the Appearance

The [`TooltipTemplate`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeriesBase.html#Syncfusion_UI_Xaml_Charts_ChartSeriesBase_TooltipTemplate) property allows you to customize the default appearance of the tooltip as explained in the following code sample.

{% tabs %}

{% highlight xaml %}

<chart:SfChart.Resources>
    <Style TargetType="Path" x:Key="style">
        <Setter Property="Stroke" Value="Black"/>
        <Setter Property="Fill" Value="LightGreen"/>
        <Setter Property="StrokeThickness" Value="2"/>
    </Style>
</chart:SfChart.Resources>

<!-- code omitted for brevity -->

<chart:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2010">

    <chart:ColumnSeries.TooltipTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock
                    Text="{Binding Item.Demand}"
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
                <TextBlock
                    Text=" : "
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
                <TextBlock
                    Text="{Binding Item.Year2010}"
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
					HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
            </StackPanel>
        </DataTemplate>
    </chart:ColumnSeries.TooltipTemplate>

</chart:ColumnSeries>

<chart:ColumnSeries
    ShowTooltip="True"
    ItemsSource="{Binding Demands}"
    XBindingPath="Demand"
    YBindingPath="Year2011">

    <chart:ColumnSeries.TooltipTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock
                    Text="{Binding Item.Demand}"
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
                <TextBlock
                    Text=" : "
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
                <TextBlock
                    Text="{Binding Item.Year2011}"
                    Foreground="Black"
                    FontWeight="Medium"
                    FontSize="12"
                    HorizontalAlignment="Center"
                    VerticalAlignment="Center"/>
            </StackPanel>
        </DataTemplate>
    </chart:ColumnSeries.TooltipTemplate>

</chart:ColumnSeries>

<!-- code omitted for brevity -->

<chart:SfChart.Behaviors>
    <chart:ChartTooltipBehavior
        Style="{StaticResource style}" />
</chart:SfChart.Behaviors>
<!-- code omitted for brevity -->

{% endhighlight %}

{% highlight c# %}

// code omitted for brevity

DataTemplate tooltip = new DataTemplate();

FrameworkElementFactory stackpanel = new FrameworkElementFactory(typeof(StackPanel));
stackpanel.SetValue(StackPanel.OrientationProperty, Orientation.Horizontal);

FrameworkElementFactory textblock = new FrameworkElementFactory(typeof(TextBlock));
textblock.SetBinding(TextBlock.TextProperty, new Binding("Item.Demand"));
textblock.SetValue(TextBlock.FontWeightProperty, FontWeights.Bold);
textblock.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);
textblock.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
textblock.SetValue(TextBlock.ForegroundProperty, new SolidColorBrush(Colors.Black));

stackpanel.AppendChild(textblock);

FrameworkElementFactory textblock1 = new FrameworkElementFactory(typeof(TextBlock));
textblock1.SetValue(TextBlock.TextProperty, " : ");
textblock1.SetValue(TextBlock.FontWeightProperty, FontWeights.Bold);
textblock1.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);
textblock1.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
textblock1.SetValue(TextBlock.ForegroundProperty, new SolidColorBrush(Colors.Black));

stackpanel.AppendChild(textblock1);

FrameworkElementFactory textblock2 = new FrameworkElementFactory(typeof(TextBlock));
textblock2.SetBinding(TextBlock.TextProperty, new Binding("Item.Year2010"));
textblock2.SetValue(TextBlock.FontWeightProperty, FontWeights.Bold);
textblock2.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);
textblock2.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
textblock2.SetValue(TextBlock.ForegroundProperty, new SolidColorBrush(Colors.Black));

stackpanel.AppendChild(textblock2);
tooltip.VisualTree = stackpanel;

ColumnSeries series1 = new ColumnSeries()
{

    ItemsSource = new ViewModel().Demands,
    XBindingPath = "Demand",
    YBindingPath = "Year2010",
    Label = "2010",
    ShowTooltip = true,
    TooltipTemplate = tooltip

};

chart.Series.Add(series1);
// code omitted for brevity
        
{% endhighlight %}

{% endtabs %}

![Tooltip customization support in WPF Chart](Interactive-Features_images/Interactive-Features_image9.png)

N> The [`ChartTooltipBehavior`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html) is commonly used for all series to customize the tooltip. You can use the attached [`ChartTooltip`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltip.html#) properties in a series if you need to customize the appearance of the tooltip based on a particular series. Series-attached properties are considered as a high precedence.

## Programmatically show or hide a tooltip

The [`ChartTooltipBehavior`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html) provides methods to show or hide a tooltip from code behind.

These methods support Cartesian typed series that use X and Y axes, such as line, area, column, bar, scatter, bubble, stacking, range, financial, statistical, histogram, and fast bitmap series. They do not support ErrorBarSeries, Polar, Radar, Pie, Doughnut, Funnel, Pyramid series.

### Show Methods

#### Show(ChartSeriesBase, Point)

Use [Show(ChartSeriesBase, Point)](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Show_Syncfusion_UI_Xaml_Charts_ChartSeriesBase_System_Windows_Point_) method to show the tooltip for a specific series.

* `series` - The series whose tooltip should be displayed. Its [ShowTooltip](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeriesBase.html#Syncfusion_UI_Xaml_Charts_ChartSeriesBase_ShowTooltip) property must be `true`.
* `point` - The plot-area location of the data point. Convert the X and Y values to plot-area coordinates with [ValueToPoint](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartBase.html#Syncfusion_UI_Xaml_Charts_ChartBase_ValueToPoint_Syncfusion_UI_Xaml_Charts_ChartAxis_System_Double_).
* The method returns `true` when the tooltip is shown or scheduled by [InitialShowDelay](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_InitialShowDelay); otherwise, it returns `false`.

{% tabs %}

{% highlight c# %}

SfChart chart = new SfChart();
// code omitted for brevity
ChartTooltipBehavior chartTooltipBehavior = new ChartTooltipBehavior();
chart.Behaviors.Add(chartTooltipBehavior);

ViewModel viewModel = new ViewModel();
ChartData dataPoint = viewModel.Data[0];

double xPoint = chart.ValueToPoint(chart.PrimaryAxis, dataPoint.XValue);
double yPoint = chart.ValueToPoint(chart.SecondaryAxis, dataPoint.YValue);

// Show the tooltip for the data point in the specified series.
bool tooltipShown = chartTooltipBehavior.Show(columnSeries, new Point(xPoint, yPoint));

{% endhighlight %}

{% endtabs %}


N> For transposed series, such as [BarSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.BarSeries.html), pass `Point.X` and `Point.Y` in the same way as for other series. The behavior swaps the coordinates internally.  Use `Show(series, point)` when overlapping series require a specific tooltip.

#### Show(double, double)

Use [Show(double, double)](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Show_System_Double_System_Double_) method to show a tooltip without specifying a series. The method shows the tooltip for the top-most visible series that contains a data point at the location.

* `xPoint` - The plot-area X-coordinate of the data point. Convert the X value to plot-area coordinates with [ValueToPoint](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartBase.html#Syncfusion_UI_Xaml_Charts_ChartBase_ValueToPoint_Syncfusion_UI_Xaml_Charts_ChartAxis_System_Double_).
* `yPoint` - The plot-area Y-coordinate of the data point. Convert the Y value to plot-area coordinates with [ValueToPoint](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartBase.html#Syncfusion_UI_Xaml_Charts_ChartBase_ValueToPoint_Syncfusion_UI_Xaml_Charts_ChartAxis_System_Double_).
* The method returns `true` when the tooltip is shown or scheduled by [InitialShowDelay](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_InitialShowDelay); otherwise, it returns `false`.

{% tabs %}

{% highlight c# %}

ChartData dataPoint = viewModel.Data[0];
double xPoint = chart.ValueToPoint(chart.PrimaryAxis, dataPoint.XValue);
double yPoint = chart.ValueToPoint(chart.SecondaryAxis, dataPoint.YValue);

// Show the tooltip for the top-most series containing a data point at this location.
bool tooltipShown = chartTooltipBehavior.Show(xPoint, yPoint);

{% endhighlight %}

{% endtabs %}

N> Call the `Show` methods after the chart is loaded. The location must contain a visible data point, and the series must have `ShowTooltip` set to `true`. If the location has no data point or the chart is not loaded, or the series is not part of the chart, the method returns `false`.

T> The existing [ShowDuration](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_ShowDuration), [InitialShowDelay](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_InitialShowDelay), [EnableAnimation](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_EnableAnimation), [TooltipTemplate](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartSeriesBase.html#Syncfusion_UI_Xaml_Charts_ChartSeriesBase_TooltipTemplate), and tooltip alignment settings apply to programmatically displayed tooltips in the same way as hover tooltips.

The Y value passed to `ValueToPoint` differs for some series:

* For 100% stacking series, pass the cumulative percentage value, not the raw view-model Y value.
* For [HistogramSeries](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.HistogramSeries.html), pass a location inside the bin, such as the bin center X and bin frequency Y. Convert the bin values with `ValueToPoint`.

### Hide Method

Use the [Hide](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_Hide) method to remove the tooltip currently displayed in the chart and stop its timers.

{% tabs %}

{% highlight c# %}

// Hide the currently displayed tooltip.
chartTooltipBehavior.Hide();

{% endhighlight %}

{% endtabs %}

N> The tooltip remains visible for the duration specified by [ShowDuration](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.Charts.ChartTooltipBehavior.html#Syncfusion_UI_Xaml_Charts_ChartTooltipBehavior_ShowDuration) and is dismissed automatically when the duration expires.

## See also

* [`How to position tooltip relative to mouse pointer in WPF Charts`](https://support.syncfusion.com/kb/article/10946/how-to-position-tooltip-relative-to-mouse-pointer-in-wpf-charts)
* [`How to customize the default tooltip background in WPF Chart`](https://support.syncfusion.com/kb/article/10945/how-to-customize-the-default-tooltip-background-in-wpf-chart)
* [`How to display additional data in the tooltip of WPF Chart`](https://support.syncfusion.com/kb/article/4956/how-to-display-additional-data-in-the-tooltip-of-wpf-chart-)
* [`How to customize the Tooltip in WPF SfChart`](https://support.syncfusion.com/kb/article/9351/how-to-customize-the-tooltip-in-wpf-sfchart)
* [`How to set the duration for WPF Chart (SfChart) tooltip`](https://support.syncfusion.com/kb/article/5118/how-to-set-the-duration-for-wpf-chart-sfchart-tooltip)
* [`How to restrict the tooltip on a WPF Chart`](https://support.syncfusion.com/kb/article/12326/how-to-restrict-the-tooltip-on-a-wpf-chart)
