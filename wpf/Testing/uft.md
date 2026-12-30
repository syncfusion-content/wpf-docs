---
layout: post
title: How to test WPF controls using UFT | Syncfusion®
description: Learn how to test Syncfusion® Essential WPF controls using QTP/UFT and its supported methods and more details.
platform: wpf
control: Testing
documentation: ug
---
# How to test WPF controls using UFT

OpenText Functional Testing (UFT), formerly known as HP QuickTest Professional (QTP) and UFT One, is an automated testing tool used to test various software applications and environments.

Syncfusion provides a QTP add-in containing custom libraries that enable OpenText Functional Testing to recognize and interact with Syncfusion WPF controls. These libraries are developed using .NET Add-in Extensibility.

## Prerequisites and Compatibility

### Prerequisites
The following table lists the prerequisites for testing Syncfusion WPF controls using OpenText Functional Testing.
<table>
<tr>
<td>
Testing Environments
</td>
<td>
OpenText Functional Testing (UFT) versions 24.2, 24.4, 25.2, 26.1, 26.3, or later, with the .NET Add-in installed and enabled.
</td>
</tr>
<tr>
<td>
.NET Framework
</td>
<td>
.NET Framework 4.6, 4.7 or later, as supported by the selected UFT version.
</td>
</tr>
<tr>
<td>
Other Requirement
</td>
<td>
Syncfusion Essential Studio WPF and the corresponding Essential QTP Add-on must be of the same version.
</td>
</tr>
</table>

### Compatibility
The following table lists the operating systems supported by recent versions of OpenText Functional Testing.

| Operating Systems | Supported Versions |
|---|---|
| Microsoft Windows 11 (64-bit) | 21H2, 22H2, 23H2, 24H2, and 25H2 |
| Microsoft Windows 10 (32-bit and 64-bit) | 21H1, 21H2, and 22H2 |
| Microsoft Windows Server | 2016, 2019, 2022, and 2025 |

N> Operating system compatibility varies depending on the UFT version. Windows 11 version 25H2 is supported by UFT 26.3 but is not listed for UFT 25.2. Windows 10 remains listed in the UFT compatibility matrix, although OpenText has announced that maintenance for Windows 10 compatibility will cease in an upcoming release. For detailed compatibility information, refer to the official [OpenText Functional Testing Support Matrix](https://admhelp.microfocus.com/uft/en/26.1-26.3/UFT_Help/Content/Landing_Pages/pam.htm).

## Installation
You can download the QTP Essential Test Studio and install using the below steps,

1.Double-click the Syncfusion Essential Test Studio Setup file.

N>
Setup - Syncfusion Essential QuickTest Professional dialog box opens.

![Shows the QTP setup](uft_images/uft_img1.png)

2.Click Next. The User Information dialog box opens.

![Add the information to install QTP setup](uft_images/uft_img2.png)

3.Enter the User Name, Organization and Unlock Key in the corresponding text boxes provided.
4.Click Next.

N>
The unlock key is validated.

5.Select the installation folder dialog box opens.

![Select the location to installation of QTP setup](uft_images/uft_img3.png)

6.To install in the default location, click Next.

N>
You can also browse to choose a location by clicking Browse.

7.Installation type dialog box opens.

![Select the installation type to install QTP setup](uft_images/uft_img4.png)

8.Choose from the options listed. For example, to install the complete setup, click Complete.
9.Click Next. The Ready to Install dialog box opens.

![Shows the installation of QTP setup](uft_images/uft_img5.png)

10.Click Install to continue with the installation.

## Enabling add-on support in UFT
During UFT installation, you must select the .NET Add-in and ALM Plugin using the options shown below.

![Select the needed feature to install UFT setup](uft_images/uft_img6.png)
![Select the needed feature to install UFT setup](uft_images/uft_img6.1.png)


## Configuring add-in assemblies for different .NET framework version

You need to configure Syncfusion add-in assemblies based on the framework version of the application that you are trying to automate. 
For example, below are the steps to configure the custom add-in assemblies of syncfusion for SfDataGrid.

1. You need to ensure that **Syncfusion.cfg**, **`ConfigFile.xsd`** and **SyncfusionTestObjects.xml** files are in the following location,
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF\Syncfusion
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF

2. Also, ensure that **Syncfusion.SfGridQTP.WPF.dll and Syncfusion.GridExt.WPF.dll** are in the following location,
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF\Syncfusion

3. When your system does not contain **Syncfusion.cfg**, **`ConfigFile.xsd`** and **SyncfusionTestObjects.xml** files in the above mentioned location, you have to copy the files from the below location based on the framework version of the application you are trying to automate.
C:\Program Files (x86)\Syncfusion\Essential QTP\{{ site.releaseversion }}\WPF\Assemblies\

N> The Syncfusion Add-in will appear in the OpenText Functional Testing – Add-in Manager window when launching OpenText Functional Testing only if the required files (**Syncfusion.cfg**, **`ConfigFile.xsd`** and **SyncfusionTestObjects.xml**) are present in the appropriate locations mentioned below:
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF\Syncfusion
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF

### Configuring add-in based on your application framework version

By Default, Syncfusion QTP or UFT add-in configured based on the higher Framework version installed in your machine. if you have developed your application is lower framework version, you to configure the right version assemblies as below,

1. Copy the custom add-in assemblies of Syncfusion from the below installed location based on the framework version of application you are trying to automate,
C:\Program Files (x86)\Syncfusion\Essential QTP\{{ site.releaseversion }}\WPF\Assemblies\ &lt;Version&gt;

2. Paste the copied assemblies to below location, 
C:\Program Files (x86)\OpenText\Functional Testing\dat\Extensibility\WPF\Syncfusion

## Create, Record and Run the tests

### Creating a new Test
1.Open UFT by double-clicking the OpenText Functional Testing Icon.

N>
The OpenText Functional Testing – Add-in Manager window appears.

2.Select the WPF check box under the Add-in header. This ensures that WPF add-in is installed. Also, you need to check the Syncfusion add-in to detect the Syncfusion Controls. When it is not selected, you cannot access the Syncfusion controls.

![Select the syncfusion checkbox for access the syncfusion control in QTP](uft_images/uft_img7.png)

3.Click OK.

N>
The OpenText Functional Testing – [Start Page] window opens.

![Shows the default UFT page](uft_images/uft_img8.png)

4.Click the File tab at the top menu, select New, and then click Test. 

![Creating New Test in UFT](uft_images/uft_img9.png)

5.The New GUI Test window appears. Enter the Name, Location, and Solution Name, then click Create.

![New GUI Test window in UFT](uft_images/uft_img9.1.png)

6.A new test is created. 
![New GUI Test](uft_images/uft_img10.png)

You can also create a new test by clicking Create New on the Start page or by selecting the New icon in the top-left corner of the toolbar, as shown in the screenshot below.

![Creating New Test in UFT](uft_images/uft_img10.1.png)

7.Click the Record icon on the toolbar to start recording.

![Record option on the toolbar](uft_images/uft_img10.2.png)

N>
Record and Run Settings dialog box opens.

8.Select the Windows Application tab.

N>
The content under the tab is displayed.

![WPF UFT displays open the Record and Run Settings dialog box](uft_images/uft_img11.png)

N>
The Record and run only option is selected by default.

9.Select the following checkbox to ensure that only the applications opened by QuickTest and added applications are tested.

      1. Applications opened by Quick Test
      2. Applications opened via the Desktop (by the Window shell)
      3. Applications specified below
      
10.To add an application for testing, click the + button in the Application details.

N>
The Application Details dialog box opens.

11.For Application and working folder field, browse and select the path of the application that has to be tested by clicking the browse button.

![Show the application details dialog box](uft_images/uft_img12.png)

12.Select the Launch application check box, to launch the application immediately after clicking OK.
13.Select Include descendant processes check box, to include all the processes that are descendant to the current process.

N>
Both Launch application and Include descendant processes check boxes are selected by default

14.Click OK.

N>
The path of the application and working folder are displayed in the Application details frame as shown in the following screenshot.

![Show the Record and Run Settings dialog of QTP](uft_images/uft_img13.png)

15.Click Apply, then click OK.

N>
The recording starts. The application in the given path is opened as shown in the following screenshot.

![Recording the test in QTP](uft_images/uft_img17.png)

### Running a Test
On recording, all the user actions performed in the control are just noted with the corresponding method names of the Syncfusion namespace. The errors can be checked while running a test. To run a test:

1.Click Run in the toolbar. The Run dialog box opens. The Results Location tab is selected by default.

![Show the Run dialog window of QTP](uft_images/uft_img18.png)

### Editing a Test
A test can be edited in either the Keyword View or the Expert View. You can switch between these views using the toolbar icon shown below.

![Keyword View or the Expert View Toggle of QTP](uft_images/uft_img20.png)

### Editing in Expert View
This view is especially provided for the experts in VB Script. In the Expert view, the VB scripts are generated while recording. You can also manually write scripts to the existing scripts in this view. So, this view can be used as a tool for managing the testing process in a more controlled manner. You can add scripts to trigger events manually.

The following image shows adding a script line to the Expert View pane.

![Shows adding a script line to the expert view pane](uft_images/uft_img19.png)

### Editing in Keyboard View
The keyword view is meant for people with no expertise in VB scripts. Keyword view contains the controls used, the user-actions or operations performed, values involved in the operation and the documentation summary in a table format. The controls used are listed under the Item header in a tree-view format as shown in the following screenshot:

![Shows adding a script line to the keyboard view pane](uft_images/uft_img20.1.png)

### Saving a Test

Saving a test is similar to saving any other document or file. To save a test, follow these steps:
1.Click the File tab to access the save options. Select Save Test As. 
![Save the test result of QTP](uft_images/uft_img21.png)
2.The Save Test As dialog box appears.
![Save Test As dialog box](uft_images/uft_img21.1.png)
3.Select the location where you want to save the test from the Look in drop-down list.
4.Enter the desired file name in the File name text box.
5.Click Save.
6.The test is saved successfully.


### Running a Saved Test
Saved tests can be replayed later. To run a saved test, follow these steps:
1.Click the File tab, select Open, and then click Test.
![Opening the Saved Test File ](uft_images/uft_img22.png)
N> The Open Test dialog box opens with a list of saved tests.
2.Select the required test. 
![Open Test dialog box](uft_images/uft_img22.1.png)
3.Click Open.

N>
The saved test is opened with its name and the complete path as the name of the window. By default, Expert View of the Test is opened.

## Supported Controls
The following controls are supported for UFT/QTP testing 

## SfDataGrid
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Parameter Explanation**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
void SetCurrentCell(int row,int col);
</td>
<td>
To Set the CurrentCell.
</td>
<td>
int row, int col
</td>
<td>
Passing current row and column index to  the SetCurrentCell method
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void GroupColumn(string columnName);
</td>
<td>
To Group the Column
</td>
<td>
String columnName
</td>
<td>
Passing MappingName for a column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void UnGroupColumn(string columnName);
</td>
<td>
To Un Group the column
</td>
<td>
String columnName
</td>
<td>
Passing MappingName for a column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void SortColumn(string columnName,string state);
</td>
<td>
To Sort the column
</td>
<td>
string columnName, string state
</td>
<td>
Passing MappingName for a column, passing sorting state whether Ascending / Descending
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void BeginEdit(int row,int col);
</td>
<td>
To Enter the Edit mode for particular cell
</td>
<td>
int row,int col
</td>
<td>
Passing current row and column index to  the BeginEdit method
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void EndEdit();
</td>
<td>
To EndEdit the current cell
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void GetRowCount();
</td>
<td>
To get the row count of the SfDataGrid
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Int
</td>
</tr>
<tr>
<td>
void GetColumnCount();
</td>
<td>
To get the column count of the SfDataGrid
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Int
</td>
</tr>
<tr>
<td>
void GetCellValue(int rowIndex, int columnIndex);
</td>
<td>
To get the value of the cell
</td>
<td>
int rowIndex, int columnIndex
</td>
<td>
Passing row and column index for a cell
</td>
<td>
Object
</td>
</tr>
</table>
<table>
<tr>
<td>
{{'**Properties**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Type**'| markdownify }}
</td>
<td>
{{'**Data Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
Int RowCount
</td>
<td>
Gets the RowCount of the SfDataGrid
</td>
<td>
N/A
</td>
<td>
Int
</td>
</tr>
<tr>
<td>
Int ColumnCount
</td>
<td>
Gets the ColumnCount of the SfDataGrid
</td>
<td>
N/A
</td>
<td>
Int
</td>
</tr>
</table>

![Testing the SfDataGrid control in QTP](uft_images/uft_img23.png)

## SfMulticolumnDropDownControl
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Parameter Explanation**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
void SetSelectedIndex(int index);
</td>
<td>
To set the SelectedIndex from the Popup
</td>
<td>
Int index
</td>
<td>
Passing columnindex to the SetSelectedIndex method
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void ShowPopup();
</td>
<td>
To open the Popup
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
void HidePopup();
</td>
<td>
To Close the Popup
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
</table>

![Testing the SfMultiColumnCDropDown control in QTP](uft_images/uft_img24.png)

## SfDataPager
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Parameter Explanation**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
void SetCurrentPage(int pageIndex
</td>
<td>
To set the current page in SfDataPager
</td>
<td>
Int pageIndex
</td>
<td>
Passing currentpage index to the SetCurrentPage method.
</td>
<td>
Void
</td>
</tr>
</table>

![Testing the SfDataPager control in QTP](uft_images/uft_img25.png)

## GridDataControl
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Parameter Explanation**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
bool IsColSorted(string colName);
</td>
<td>
Identify whether the column is sorted or not.
</td>
<td>
String colName
</td>
<td>
Passing the MappingName of the column
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
bool HasMappingName(string mappingName);
</td>
<td>
Identify whether the given MappingName is present for the Grid.
</td>
<td>
String MappingName
</td>
<td>
Passing MappingName for a column
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
bool IsGroupsExpanded();
</td>
<td>
Check whether the Groups are expanded or not
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
bool IsRecord(int recordIndex);
</td>
<td>
Check the record based on the record index
</td>
<td>
int recordIndex
</td>
<td>
Passing record index
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
bool IsRecordExpanded(int recordIndex);
</td>
<td>
Check whether  the record is Expanded
</td>
<td>
int recordIndex
</td>
<td>
Passing record index
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
bool IsGroupRow(int rowIndex);
</td>
<td>
Check whether the row is GroupRow
</td>
<td>
int rowIndex
</td>
<td>
Passing row index
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
Int GetChildCount()
</td>
<td>
Gets the Groups count
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Int
</td>
</tr>
<tr>
<td>
Void ScrollToRowIint row)
</td>
<td>
Move the cursor to specified row index
</td>
<td>
int row
</td>
<td>
Passing the row index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
ScrollToCol(int col)
</td>
<td>
Move the cursor to specified column index
</td>
<td>
int col
</td>
<td>
Passing the column index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void MoveTo(int row)
</td>
<td>
Move the currentcell to particular row index
</td>
<td>
int row
</td>
<td>
Passing the row index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void SortColumn(string colName,string sortOrder)
</td>
<td>
Sorting the column
</td>
<td>
String colName, string sortOrder
</td>
<td>
Passing the column MappingName and sort direction
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void GroupBy(string colName)
</td>
<td>
Grouping the column
</td>
<td>
Sting colName
</td>
<td>
Passing the column MappingName 
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ExpandAllGroups()
</td>
<td>
To expanding the all groups
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseAllGroups()
</td>
<td>
To collapsing the all groups
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ExpandGroup(int recordIndex)
</td>
<td>
To expand the group based on the record index.
</td>
<td>
int recordIndex
</td>
<td>
Passing the record index.
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseGroup(int recordIndex)
</td>
<td>
To collapse the group based on the record index.
</td>
<td>
int recordIndex
</td>
<td>
Passing the record index.
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ExpandAllRecords()
</td>
<td>
To Expand all nested records.
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseAllRecords()
</td>
<td>
To Collapse all records
</td>
<td>
NA
</td>
<td>
-
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ExpandRecord(int recordIndex)
</td>
<td>
To Expand the particular record based on the record index.
</td>
<td>
int recordIndex
</td>
<td>
Passing the record index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseRecord(int recordIndex)
</td>
<td>
To collapse the particular record based on the record index.
</td>
<td>
int recordIndex
</td>
<td>
Passing the record index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void AddVisibleColumn(string MappingName, string HeaderText)
</td>
<td>
To add the new visiblecolumn
</td>
<td>
String MappingName, String HeaderText
</td>
<td>
Passing the MappingName and HeaderText for the column.
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void InsertVisibleColumn(int insertAt, string MappingName, string headerText)
</td>
<td>
To insert the visible column for particular index.
</td>
<td>
int insertAt,string MappingName, string headerText
</td>
<td>
Passing the column index, MappingName and HeaderText for the column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void RemoveVisibleColumn(string colName)
</td>
<td>
To remove the visiblecolumn
</td>
<td>
String colName
</td>
<td>
Passing the MappingName for a column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void GetColSortOrder(string colName)
</td>
<td>
To get the column sorting order
</td>
<td>
String colName
</td>
<td>
Passing the MappingName for a column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void MoveCurrentCellTo(int rowIndex, int columnIndex)
</td>
<td>
To move the current cell to particular row and column index.
</td>
<td>
int rowIndex, int columnIndex
</td>
<td>
Passing the row and column index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void MoveCurrentCellTo(int rowIndex)
</td>
<td>
To move the current cell to particular row index.
</td>
<td>
int rowIndex
</td>
<td>
Passing the row index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void MoveTo(Object o)
</td>
<td>
To move the current cell to particular row and column index.
</td>
<td>
Object o
</td>
<td>
Passing the underlying object
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Bool isRecordAvailable(Object o)
</td>
<td>
To check whether the record is available or not
</td>
<td>
Object o
</td>
<td>
Passing the underlying object
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
Bool IsReadOnly(int row, int col)
</td>
<td>
To check whether the cell is readonly or not
</td>
<td>
int row, int col
</td>
<td>
Passing the row and column index
</td>
<td>
Bool
</td>
</tr>
<tr>
<td>
Void CellClick(int row, int col)
</td>
<td>
To move the focus to the particular cell
</td>
<td>
int row, int col
</td>
<td>
Passing row and column index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ResizeColumns(int fromColumn, int to, double width)
</td>
<td>
To resize the column
</td>
<td>
int fromColumn, int to, double width
</td>
<td>
Passing the from column index, to column index and width of the column
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ResizeRows(int fromRow, int to, int height)
</td>
<td>
To resize the row
</td>
<td>
int fromRow, int to, double height
</td>
<td>
Passing the from row index, to row index and height of the row
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void GetCellValue(int row, int col)
</td>
<td>
To get the particular cell value
</td>
<td>
int row, int col
</td>
<td>
Passing the row and column index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void GetCellType(int row, int col)
</td>
<td>
To get the particular cell type
</td>
<td>
int row, int col
</td>
<td>
Passing the row and column index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Double GetCellProperty(int row, int col, string value) 
</td>
<td>
To get the x/y/height/width for particular cell
</td>
<td>
int row, int col
</td>
<td>
Passing the row and column, string value
</td>
<td>
Double
</td>
</tr>
<tr>
<td>
Void SetCurrentCell(int row, int col)
</td>
<td>
To set the currentcell to particular row and column index
</td>
<td>
int row, int col
</td>
<td>
Passing the row and column index
</td>
<td>
Void
</td>
</tr>
</table>

## GridTreeControl
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Parameter Explanation**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
Void ExpandAllNodes()
</td>
<td>
To expand all nodes in GridTreeControl
</td>
<td>
-
</td>
<td>
-

</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void ExpandNode(int rowIndex)
</td>
<td>
To expand the particular code
</td>
<td>
int rowindex
</td>
<td>
Passing the row index
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseAllNodes()
</td>
<td>
To collapse the all nodes
</td>
<td>
-
</td>
<td>
  -
</td>
<td>
Void
</td>
</tr>
<tr>
<td>
Void CollapseNode(int rowIndex)
</td>
<td>
To collapse the particular node
</td>
<td>
Int rowindex
</td>
<td>
Passing the row index
</td>
<td>
Void
</td>
</tr>
</table>

## Grid Control
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
bool SetCurrentCell(int row, int col)
</td>
<td>
Sets the CurrentCell based on Row and Column parameters.
</td>
<td>
int row, int col
</td>
<td>
bool
</td>
</tr>
<tr>
<td>
bool SetChkBoxCell(int row, int col, bool val)
</td>
<td>
Sets the CheckBoxCell value by using Row, Column and Value parameters.
</td>
<td>
int row, int col, bool val
</td>
<td>
bool
</td>
</tr>
<tr>
<td>
bool IsFormulaCell(int row, int col)
</td>
<td>
Finds whether the cell is a formula cell.
</td>
<td>
int row, int col
</td>
<td>
bool
</td>
</tr>
<tr>
<td>
int GetSelectedRowIndex()
</td>
<td>
Gets the selected row from Grid.
</td>
<td>
NA
</td>
<td>
int
</td>
</tr>
<tr>
<td>
int GetSelectedColIndex()
</td>
<td>
Gets the selected Column from Grid.
</td>
<td>
NA
</td>
<td>
int
</td>
</tr>
<tr>
<td>
void SetCellData(int row, int col, string val)
</td>
<td>
Sets the cell data by using Row, Column and Value parameters.
</td>
<td>
int row, int col, string val
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void InsertColumns(int col, int count)
</td>
<td>
Inserts the column by using Count and Target parameters.
</td>
<td>
int col, int count
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void InsertRows(int row, int count)
</td>
<td>
Inserts the row by using Count and Target parameters.
</td>
<td>
int row, int count
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void RemoveColumns(int col, int count)
</td>
<td>
Removes the columns by using Row parameter.
</td>
<td>
int col, int count
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void RemoveRows(int row, int count)
</td>
<td>
Removes the Rows by using Row parameter.
</td>
<td>
int row, int count
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void MoveRows(int removeAtRowIndex, int count, int insertAtRowIndex)
</td>
<td>
Moves the row by using From and Target parameters.
</td>
<td>
int removeAtRowIndex, int count, int insertAtRowIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void MoveColumns(int removeAtColIndex, int count, int insertAtColIndex)
</td>
<td>
Moves the column by using From and Target parameters.
</td>
<td>
int removeAtColIndex, int count, int insertAtColIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void CellClick(int row, int col)
</td>
<td>
Performs a click action to the cell by using row and column parameters.
</td>
<td>
int row, int col
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ResizeColumns(int fromColumn, int to, int width)
</td>
<td>
Resizes the column by using column parameter.
</td>
<td>
int fromColumn, int to, int width
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ResizeRows(int fromRow, int to, int height)
</td>
<td>
Resizes the row by using row parameter.
</td>
<td>
int fromRow, int to, int height
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void SetScrollPosition( int vScrollPosition, int hScrollPosition)
</td>
<td>
Sets the scroll position based on vScrollPosition and hScrollPosition parameters.
</td>
<td>
int vScrollPosition, int hScrollPosition
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void SelectRange(int topRow, int leftCol, int bottomRow, int rightCol)
</td>
<td>
SelectRange by using Top,Left,Right and Bottom parameters.
</td>
<td>
int topRow, int leftCol, int bottomRow, int rightCol
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ScrollInToView(int row, int col)
</td>
<td>
Scrolls the cell into view, based on Row and Column parameters.
</td>
<td>
int row, int col
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void HideRows(int fromRow, int to)
</td>
<td>
Hides rows based on Row parameter.
</td>
<td>
int fromRow, int to
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void HideCols(int fromCol, int to)
</td>
<td>
Hides columns based on Column parameter.
</td>
<td>
int fromCol, int to
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ShowHiddenRows(int fromRow, int to)
</td>
<td>
Shows the hidden Rows in Grid.
</td>
<td>
int fromRow, int to
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ShowHiddenCols(int fromCol, int to)
</td>
<td>
Shows the hidden Columns in Grid.
</td>
<td>
int fromCol, int to
</td>
<td>
void
</td>
</tr>
<tr>
<td>
string GetCellType(int row, int col)
</td>
<td>
Gets the CellType as a string value based on Row and Column parameters.
</td>
<td>
int row, int col
</td>
<td>
string
</td>
</tr>
<tr>
<td>
string GetCellBackground(int row, int col)
</td>
<td>
Gets the background color as string value based on Row and Column parameter.
</td>
<td>
int row, int col
</td>
<td>
string
</td>
</tr>
<tr>
<td>
string GetCellForeground(int row, int col)
</td>
<td>
Gets the foreground color as string value, based on Row and Column parameters.
</td>
<td>
int row, int col
</td>
<td>
string
</td>
</tr>
<tr>
<td>
string GetFormattedText(int row, int col)
</td>
<td>
Gets the formatted text as string value based on Row and Column parameters.
</td>
<td>
int row, int col
</td>
<td>
string
</td>
</tr>
</table>
<table>
<tr>
<td>
{{'**Properties**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Type**'| markdownify }}
</td>
<td>
{{'**Data Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
Int RowCount
</td>
<td>
Gets the RowCount of the SfDataGrid
</td>
<td>
N/A
</td>
<td>
Int
</td>
</tr>
<tr>
<td>
Int ColumnCount
</td>
<td>
Gets the ColumnCount of the SfDataGrid
</td>
<td>
N/A
</td>
<td>
Int
</td>
</tr>
</table>

## Chart
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Type**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
<td>
{{'**Refresh links**'| markdownify }}
</td>
</tr>
<tr>
<td>
SetScrollPosition
</td>
<td>
To record the scrolling of Chart Area.
</td>
<td>
(int area, int axis, double zoomposition)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ChartSegmentDragging
</td>
<td>
Denotes the Segment that is dragged.
</td>
<td>
(int series, int segment)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ChartZoomedIn
</td>
<td>
To record the Zoom in of Chart Area
</td>
<td>
(int areaindex, double xzoomFactor, double yzoomFactor)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ChartZoomedOut
</td>
<td>
To record the zoom out Chart Area.
</td>
<td>
(int areaindex, double xzoomFactor, double yzoomFactor)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ChartZoomReset
</td>
<td>
To record the Chart Area reset.
</td>
<td>
(int areaindex, double xzoomFactor, double yzoomFactor)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ChartPanning
</td>
<td>
To record the panning of Chart Area.
</td>
<td>
(int area, double zoomXPosition, double zoomYPosition)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
LegendLocationChanged
</td>
<td>
To record the change in location of Legend.
</td>
<td>
(double dockX, double dockY)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
ContextMenuOpening
</td>
<td>
To record the ContextMenu support.
</td>
<td>
(double isOpen)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
<tr>
<td>
InteractiveCursorLocationChanged
</td>
<td>
To record the Interactive Cursor.
</td>
<td>
(double offsetX, double offsetY, int areaindex)
</td>
<td>
NA
</td>
<td>
Void
</td>
<td>
NA
</td>
</tr>
</table>

## SfChart
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
void SelectionChanged(int selectedIndex, int seriesIndex)
</td>
<td>
To record select the segment /series by using selected index and series index parameter
</td>
<td>
int selectedIndex, int seriesIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ZoomChanged(double zoomFactor, double zoomPosition, int axisIndex);
</td>
<td>
To set the zoom factor and zoom position to the chart axis in order to zoom-in/ zoom-out chart.
</td>
<td>
double zoomFactor, double zoomPosition, int axisIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void PanChanged(double zoomPosition, int axisIndex)
</td>
<td>
To set the zoom position to the chart axis in order to pan the chart.
</td>
<td>
double zoomPosition, int axisIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void ResetZoom(int axisIndex);
</td>
<td>
To reset the zoom position and zoom factor value to the chart axis.
</td>
<td>
int axisIndex
</td>
<td>
void
</td>
</tr>
<tr>
<td>
void DraggingAnnotation(double x1, double x2, double y1, double y2, int index)
</td>
<td>
To set the selected annotation position by X1, X2, Y1 and Y2 parameters.
</td>
<td>
double x1, double x2, double y1, double y2, int index
</td>
<td>
Void
</td>
</tr>
</table>

## PivotGrid
<table>
<tr>
<td>
{{'**Method**'| markdownify }}
</td>
<td>
{{'**Description**'| markdownify }}
</td>
<td>
{{'**Parameters**'| markdownify }}
</td>
<td>
{{'**Return Type**'| markdownify }}
</td>
</tr>
<tr>
<td>
void ShowGroupingBar()<br/><br/></td>
<td>
Sets the GroupingBar properties of PivotGrid when ShowGroupingBar value is true.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
void ResizeColumns(int left, int right, double width);<br/><br/></td>
<td>
Resizes the column of internal Grid for desired width.<br/><br/></td>
<td>
int left, int right, double width<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
void ResizeRows(int top, int bottom, double height);<br/><br/></td>
<td>
Resizes the row of internal Grid for desired height.<br/><br/></td>
<td>
int top, int bottom, double height<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
bool LoadInBackgroundCompleted()<br/><br/></td>
<td>
Returns the value as true once the LoadInBackground action has been completed.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool AllowSelection()<br/><br/></td>
<td>
Returns the value when selecting the cells of internal Grid.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool AllowSelectionWithHeaders();<br/><br/></td>
<td>
Return the value when selecting the value cells along with headers of PivotGrid.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
void CellClick(int rowIndex, int colIndex);<br/><br/></td>
<td>
Performs the click action to the cell of internal Grid by using specific row, column.<br/><br/></td>
<td>
int rowIndex, int colIndex<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
void ExpandAll()<br/><br/></td>
<td>
Expands all the rows or columns of PivotGrid.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
void CollapseAll()<br/><br/></td>
<td>
Collapses all the rows or columns of PivotGrid.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
void<br/><br/></td>
</tr>
<tr>
<td>
bool SortBegin()<br/><br/></td>
<td>
Indicates whether the sorting operation has been started when sorting the values of PivotGrid.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool SortCompleted()<br/><br/></td>
<td>
Indicates whether the sorting operation has been completed when the values of PivotGrid have sorted.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool CanDrop()<br/><br/></td>
<td>
Returns the value when the PivotItem has been dropped between GroupingBar fields.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool ContextMenuOpening()<br/><br/></td>
<td>
Returns the value when opening the context menu of PivotItem.<br/><br/></td>
<td>
N/A<br/><br/></td>
<td>
bool<br/><br/></td>
</tr>
<tr>
<td>
bool FilterPopupOpened()
</td>
<td>
Returns the value when clicking the filter popup of any PivotItem to filter the values.
</td>
<td>
N/A
</td>
<td>
bool
</td>
</tr>
<tr>
<td>
bool FilterActionCompleted()
</td>
<td>
Indicates whether the filtering action has been completed if the values are added in filters of PivotGrid.
</td>
<td>
N/A
</td>
<td>
bool
</td>
</tr>
</table>
