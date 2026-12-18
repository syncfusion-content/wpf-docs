---
layout: post
title: Getting Started with WPF Smith Chart control | Syncfusion®
description: Learn how to get started with the Syncfusion® WPF Smith Chart control. Explore setup, features, examples, and customization options.
platform: wpf
control: SfSmithChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Getting Started with WPF Smith Chart control

This section explains the steps required to build the application with WPF Smith Chart.

## Steps

1. Create a new WPF project using Visual Studio. For more [details](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2008/bb546958(v=vs.90)).
2. Add the WPF Smith Chart assembly to your application. 
3. Initialize the smith chart control.
4. Add a header to the smith chart control.
5. Add series to the smith chart control.
6. Add legends for the series.
   
These steps are explained below in both XAML and code behind.


## Create a simple smith chart from XAML

### Adding assembly reference

1. Open the Add Reference window in your project.
2. Choose Windows > Extensions > Syncfusion.SfSmithChart.WPF.

![Reference Manager Dialog Windows in Visual Studio](Getting-Started_images/Getting-Started_img1.png)

3. Select the .NET Framework version with respect to your application. The version can be identified as below:

<table>
<tr>
<td>
XX.X450.0.X
</td> 
 <td>4.5 Framework
 </td>
 </tr>
<tr>
<td>XX.X451.0.X
</td>
<td>4.5.1 Framework
</td>
</tr>
<tr>
<td>XX.X460.0.X
</td>
<td>4.6 Framework
</td>
</tr>
</table>

4. Add the following namespace in your XAML window.

{% capture codesnippet1 %}
{% highlight xaml %}
xmlns:syncfusion="clr-namespace:Syncfusion.UI.Xaml.SmithChart;assembly=Syncfusion.SfSmithChart.WPF"
{% endhighlight %}
{% endcapture %}
{{ codesnippet1 | OrderList_Indent_Level_1 }}



### Add WPF Smith Chart from Toolbox

Drag and drop the SfSmithChart control from the Toolbox into your application.

![Visual Studio Toolbox](Getting-Started_images/Getting-Started_img2.png)

Now, the Syncfusion.SfSmithChart.WPF reference has been added to the application references and the xmlns namespace code has been generated in MainWindow.xaml as below.

![Project Solution Window contains SfSmithChart reference](Getting-Started_images/Getting-Started_img3.png)


![Added namespace for SfSmithChart control in MainWindow](Getting-Started_images/Getting-Started_img4.png)


In this section, the data in the following table is used for demonstration.

**Impedance** **Transmission** **of** **SmithChart**

<table>
<tr>
<th>
Resistance
</th>
<th>
Reactance
</th>
</tr>
<tr>
<td>
0
</td>
<td>
0.05
</td>
</tr>
<tr>
<td>
0.3
</td>
<td>
0.1
</td>
</tr>
<tr>
<td>
0.5
</td>
<td>
0.2
</td>
</tr>
<tr>
<td>
1.0
</td>
<td>
0.4
</td>
</tr>
<tr>
<td>
1.5
</td>
<td>
0.5
</td>
</tr>
<tr>
<td>
2.0
</td>
<td>
0.5
</td>
</tr>
<tr>
<td>
2.5
</td>
<td>
0.4
</td>
</tr>
<tr>
<td>
3.5
</td>
<td>
0.0
</td>
</tr>
<tr>
<td>
4.5
</td>
<td>
-0.5
</td>
</tr>
<tr>
<td>
5.0
</td>
<td>
-1.0
</td>
</tr>
<tr>
<td>
6.0
</td>
<td>
-1.5
</td>
</tr>
<tr>
<td>
7.0
</td>
<td>
-2.5
</td>
</tr>
<tr>
<td>
8.0
</td>
<td>
-3.5
</td>
</tr>
<tr>
<td>
9.0
</td>
<td>
-4.5
</td>
</tr>
<tr>
<td>
10
</td>
<td>
-10
</td>
</tr>
<tr>
<td>
20
</td>
<td>
-50
</td>
</tr>
</table>

Before proceeding with the smith chart, create a data model with the above details as follows.

{% highlight C# %}
    public class TransmissionData
    {
        public double Resistance { get; set; }

        public double Reactance { get; set; }
    }
{% endhighlight %}

Create a collection property in the MainWindow class as below:

{% highlight C# %}
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        public ObservableCollection<TransmissionData> Data { get; set; } 
    }
{% endhighlight %}

Add the values to this Data property with the values illustrated in the above table.

{% highlight C# %}

    public MainWindow()
    { 
        InitializeComponent();

        Data = new ObservableCollection<TransmissionData>();

        Data.Add(new TransmissionData() { Resistance = 0, Reactance = 0.05 });
        Data.Add(new TransmissionData() { Resistance = 0.3, Reactance = 0.1 });
        Data.Add(new TransmissionData() { Resistance = 0.5, Reactance = 0.2 });
        Data.Add(new TransmissionData() { Resistance = 1.0, Reactance = 0.4 });
        Data.Add(new TransmissionData() { Resistance = 1.5, Reactance = 0.5 });
        Data.Add(new TransmissionData() { Resistance = 2.0, Reactance = 0.5 });
        Data.Add(new TransmissionData() { Resistance = 2.5, Reactance = 0.4 });
        Data.Add(new TransmissionData() { Resistance = 3.5, Reactance = 0.0 });
        Data.Add(new TransmissionData() { Resistance = 4.5, Reactance = -0.5 });
        Data.Add(new TransmissionData() { Resistance = 5, Reactance = -1.0 });
        Data.Add(new TransmissionData() { Resistance = 6, Reactance = -1.5 });
        Data.Add(new TransmissionData() { Resistance = 7, Reactance = -2.5 });
        Data.Add(new TransmissionData() { Resistance = 8, Reactance = -3.5 });
        Data.Add(new TransmissionData() { Resistance = 9, Reactance = -4.5 });
        Data.Add(new TransmissionData() { Resistance = 10, Reactance = -10 });
        Data.Add(new TransmissionData() { Resistance = 20, Reactance = -50 });
    }  
      
{% endhighlight %}


### Initialize the smith chart 

To initialize the smith chart, use the following class Syncfusion.UI.Xaml.SmithChart.SfSmithChart.

{% highlight xaml %}

<syncfusion:SfSmithChart>

</syncfusion:SfSmithChart>

{% endhighlight %}

![SmithChart with default axes](Getting-Started_images/Getting-Started_img5.png)


### Add a header to the smith chart

The header of the smith chart acts as the title and it is used to identify the purpose of the smith chart. 

Specify **Impedance Transmission** as header in the below code example.

{% highlight xaml %}

    <Grid>

        <syncfusion:SfSmithChart Header="Impedance Transmission" Height="400" Width="500">
            
        </syncfusion:SfSmithChart>

    </Grid>

{% endhighlight %}

### Adding Axes

The following code example illustrates how to add and customize the resistance (Horizontal) and reactance (Radial) axes in the WPF Smith Chart.

{% highlight xaml %}

    <syncfusion:SfSmithChart.HorizontalAxis>
        <syncfusion:HorizontalAxis FontSize="11" FontFamily="Segoe UI"></syncfusion:HorizontalAxis>
    </syncfusion:SfSmithChart.HorizontalAxis>
    <syncfusion:SfSmithChart.RadialAxis>
        <syncfusion:RadialAxis FontSize="11" FontFamily="Segoe UI"></syncfusion:RadialAxis>
    </syncfusion:SfSmithChart.RadialAxis>

{% endhighlight %}


![SmithChart with header and axis customization](Getting-Started_images/Getting-Started_img6.png)


### Adding series 

You can plot a line on the smith chart by adding a line series.

Initialize the series for representing the **Transmission Data**.

{% highlight xaml %}
    <syncfusion:LineSeries>                
    </syncfusion:LineSeries>		
{% endhighlight %}

After the series has been added, add the ItemsSource, ResistancePath, and ReactancePath APIs to populate the data in the smith chart.

* `ItemsSource` - It is a property to hold the data source; the data source or data collection can be bound with ItemsSource. 
* `ResistancePath` - It is a string property, used to map properties. It needs to be bound with Resistance Axis (or HorizontalAxis). It is like a value member path in ListBox.
* `ReactancePath` - It is a string property, used to map properties. It needs to be bound with the Reactance Axis (or RadialAxis). It is like a value member path in ListBox.
* `Label` - This property gives names for the series, which in turn mapped to the Legend.

{% highlight xaml %}
        
    <syncfusion:LineSeries ResistancePath="Resistance" ReactancePath="Reactance" ItemsSource="{Binding Data}" Label="TransmissionLine">                
    </syncfusion:LineSeries>
		
{% endhighlight %}


### Adding legends to the smith chart

The following code example illustrates how to add the syntax [`legends`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.SmithChart.SfSmithChart.html#Syncfusion_UI_Xaml_SmithChart_SfSmithChart_Legend) in the smith chart.

{% highlight xaml %}

    <syncfusion:SfSmithChart.Legend>
        <syncfusion:SmithChartLegend>
		</syncfusion:SmithChartLegend>
    </syncfusion:SfSmithChart.Legend>

{% endhighlight %}

Now, the smith chart has been prepared to demonstrate the studies related to the Transmission Line of Impedance. 

The following code example illustrates the complete code for creating a smith chart.

{% tabs %}

{% highlight xaml %}

        <syncfusion:SfSmithChart Header="Impedance Transmission" Height="400" Width="500">
            <!--Initialize the resistance axis for SfSmithChart-->
            <syncfusion:SfSmithChart.HorizontalAxis>
                <syncfusion:HorizontalAxis FontSize="11"></syncfusion:HorizontalAxis>
            </syncfusion:SfSmithChart.HorizontalAxis>
            <!--Initialize the reactance axis for SfSmithChart-->
            <syncfusion:SfSmithChart.RadialAxis>
                <syncfusion:RadialAxis FontSize="11"></syncfusion:RadialAxis>
            </syncfusion:SfSmithChart.RadialAxis>
            <!--Adding Legend to the SfSmithChart-->
            <syncfusion:SfSmithChart.Legend>
                <syncfusion:SmithChartLegend></syncfusion:SmithChartLegend>
            </syncfusion:SfSmithChart.Legend>
            <!--Initialize the series for SfSmithChart-->
            <syncfusion:LineSeries ResistancePath="Resistance" ReactancePath="Reactance" ItemsSource="{Binding Data}" Label="TransmissionLine">                
            </syncfusion:LineSeries>
        </syncfusion:SfSmithChart>

{% endhighlight %}

{% highlight C# %}

    public partial class MainWindow : Window
    {
        public ObservableCollection<TransmissionData> Data { get; set; } 
        public MainWindow()
        {
            this.DataContext = this;
            InitializeComponent();

            Data = new ObservableCollection<TransmissionData>();

            Data.Add(new TransmissionData() { Resistance = 0, Reactance = 0.05 });
            Data.Add(new TransmissionData() { Resistance = 0.3, Reactance = 0.1 });
            Data.Add(new TransmissionData() { Resistance = 0.5, Reactance = 0.2 });
            Data.Add(new TransmissionData() { Resistance = 1.0, Reactance = 0.4 });
            Data.Add(new TransmissionData() { Resistance = 1.5, Reactance = 0.5 });
            Data.Add(new TransmissionData() { Resistance = 2.0, Reactance = 0.5 });
            Data.Add(new TransmissionData() { Resistance = 2.5, Reactance = 0.4 });
            Data.Add(new TransmissionData() { Resistance = 3.5, Reactance = 0.0 });
            Data.Add(new TransmissionData() { Resistance = 4.5, Reactance = -0.5 });
            Data.Add(new TransmissionData() { Resistance = 5, Reactance = -1.0 });
            Data.Add(new TransmissionData() { Resistance = 6, Reactance = -1.5 });
            Data.Add(new TransmissionData() { Resistance = 7, Reactance = -2.5 });
            Data.Add(new TransmissionData() { Resistance = 8, Reactance = -3.5 });
            Data.Add(new TransmissionData() { Resistance = 9, Reactance = -4.5 });
            Data.Add(new TransmissionData() { Resistance = 10, Reactance = -10 });
            Data.Add(new TransmissionData() { Resistance = 20, Reactance = -50 });
        }
    }
  

    public class TransmissionData
    {
        public double Resistance { get; set; }

        public double Reactance { get; set; }
    }

{% endhighlight %}
    
{% endtabs %}
    
    
The following smith chart is created as the result of above codes.

![WPF Smith Chart with Line series including legend](Getting-Started_images/Getting-Started_img7.png)


## Create a simple smith chart from code behind (C#)

Some developers prefer code behind as the first approach for development to create things dynamically. This section explains the steps required to create WPF Smith Chart from code behind.

### Adding assembly reference

1. Open the Add Reference window in your project.
2. Choose Windows > Extensions >Syncfusion.SfSmithChart.WPF
3. Add the following namespace in your C# file, MainWindow.xaml.cs.

{% capture codesnippet2 %}
{% highlight c# %}

using Syncfusion.UI.Xaml.SmithChart;

{% endhighlight  %}
{% endcapture %}
{{ codesnippet2 | OrderList_Indent_Level_1 }}

### Initialize the chart

To initialize the chart, create an instance for the WPF Smith Chart as below.

{% highlight c# %}

SfSmithChart chart = new SfSmithChart();

{% endhighlight  %}

![SmithChart with default axes](Getting-Started_images/Getting-Started_img5.png)

### Adding header to the smith chart

The header of the smith chart acts as the title and it is used to identify the purpose of the smith chart.

{% highlight c# %}

chart.Header = "Impedance Transmission";

{% endhighlight  %}


### Adding Axes

The following code example illustrates how to add and customize the resistance (Horizontal) and reactance (Radial) axes to the WPF Smith Chart.

{% highlight c# %}

    //Customizing horizontal(Resistance) axis to the smith chart 
    chart.HorizontalAxis = new HorizontalAxis();
    chart.HorizontalAxis.FontSize = 11;
	chart.HorizontalAxis.FontFamily = new FontFamily("Segoe UI");

    //Customizing radial(Reactance) axis to the smith chart 
    chart.RadialAxis = new RadialAxis();
    chart.RadialAxis.FontSize = 11;
	chart.RadialAxis.FontFamily = new FontFamily("Segoe UI");

{% endhighlight  %}

![SmithChart with header and axis customization](Getting-Started_images/Getting-Started_img6.png)

### Adding series

You can plot a line on the smith chart by adding a line series.

Initialize the series for representing the **Transmission Data**.

{% highlight c# %}

LineSeries series = new LineSeries();

{% endhighlight  %}

After the series has been added, add the ItemsSource, ResistancePath, and ReactancePath APIs to populate the data in the smith chart.

* `ItemsSource` - It is a property to hold the data source; the data source or data collection can be bound with ItemsSource. 
* `ResistancePath` - It is a string property, used to map properties. It needs to be bound with Resistance Axis (or HorizontalAxis). It is like a value member path in ListBox.
* `ReactancePath` - It is a string property, used to map properties. It needs to be bound with the Reactance Axis (or RadialAxis). It is like a value member path in ListBox.
* `Label` - This property gives names for the series, which in turn mapped to the Legend.

{% highlight c# %}

    LineSeries series = new LineSeries();
    series.ItemsSource = Data;
    series.ResistancePath = "Resistance";
    series.ReactancePath = "Reactance";
	series.Label = "TransmissionLine";
	chart.Series.Add(series);

{% endhighlight  %}

### Adding legends to the chart

The following code example illustrates how to add [`legends`](https://help.syncfusion.com/cr/wpf/Syncfusion.UI.Xaml.SmithChart.SfSmithChart.html#Syncfusion_UI_Xaml_SmithChart_SfSmithChart_Legend) to your smith chart.

{% highlight c# %}

    SmithChartLegend legend = new SmithChartLegend();

    chart.Legend = legend;

{% endhighlight  %}

Now, the smith chart has been prepared to demonstrate the studies related to the Transmission Line of Impedance. 

The following code example illustrates the complete code for creating a smith chart.

{% highlight c# %}

        SfSmithChart chart = new SfSmithChart();

        chart.Header = "Impedance Transmission";
        
        //Customizing horizontal(Resistance) axis to the smith chart 
        chart.HorizontalAxis = new HorizontalAxis();
        chart.HorizontalAxis.FontSize = 11;
        chart.HorizontalAxis.FontFamily = new FontFamily("Segoe UI");

        //Customizing radial(Reactance) axis to the smith chart 
        chart.RadialAxis = new RadialAxis();
        chart.RadialAxis.FontSize = 11;
        chart.RadialAxis.FontFamily = new FontFamily("Segoe UI");

        //Adding series to SmithChart
        LineSeries series = new LineSeries();
        series.ItemsSource = Data;
        series.ResistancePath = "Resistance";
        series.ReactancePath = "Reactance";
        series.Label = "TransmissionLine";

        chart.Series.Add(series);

        //Adding legend to the SmithChart
        SmithChartLegend legend = new SmithChartLegend();
        chart.Legend = legend;

        this.DataContext = this;

        //Setting SmithChart as a Content for the Grid in Page
        this.Grid1.Children.Add(chart);

{% endhighlight  %}

The following output is displayed as the result of above code example.

![WPF Smith Chart with Line series including legend](Getting-Started_images/Getting-Started_img7.png)

## Theme

The smith chart supports various built-in themes. Refer to the below links to apply themes for the smith chart,

  * [Apply theme using SfSkinManager](https://help.syncfusion.com/wpf/themes/skin-manager)
	
  * [Create a custom theme using ThemeStudio](https://help.syncfusion.com/wpf/themes/theme-studio#creating-custom-theme)

![Setting theme to WPF Smith Chart](Getting-Started_images/Theme.png)