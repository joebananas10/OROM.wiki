Welcome to the OROM wiki!
# Request For Comment

* TITLE:	Open Reporting Object Model
* Authors:	Ed Reed
* Date Created: 10/28/2024
* Status:	Proposed


## 1. Executive Summary:
The Open Reporting Object Model (OROM) proposes a standardized, JSON-based approach to reporting, addressing challenges posed by fragmented, platform-specific solutions. OROM enables reports to be defined once and used across various platforms—ensuring consistency, efficiency, and ease of maintenance. Through this unified model, reports can be displayed in web, mobile, and desktop environments while maintaining a consistent structure.
The model’s benefits include cross-platform compatibility, streamlined maintenance, and a cohesive user experience for reporting across applications. OROM offers a future-oriented solution that minimizes redundancy and supports fast, flexible reporting across the organization.


## 2. Problem to address:
Reporting is often an afterthought in application development, resulting in reports that are difficult to edit and maintain. This fragmented approach creates inconsistencies across the reports within an application and the platforms they’re used on. This increases the cost of and time to implement new reports by requiring redundant development efforts and leading users to seek external solutions, making application support complex and inconsistent.

## 3. Proposed Solution:
I would like to propose an alternative approach that I’m calling the Open Reporting Object Model, OROM. The object model is built using JSON and contains all the necessary elements of a report. The application or reporting UI for the use is generic in its function, it simply takes the JSON report object and displays the contents of the object in a method that is applicable to that platform, simply functioning as a report object interpreter. If the platform is a web page, then the report object interpreter displays the elements of the report object in a method that is consistent with that platform. No matter what the elements of the report object are, the generic reporting platform displays all the elements accordingly. If the platform is an Excel workbook, or mobile application, or even a Power Bi data source, they all function generically within the confines of that platform.
An example report object might look like this.

     {
       "title": "Sample Report",
       "description": "This is a sample report.",
       "creator": "Some Guy",
       "datecreated": null,
       "header": [
          {
             "main": "Sample Report",
             "sub": null
             "formatting": [
                {
                   "mainfont": null,
                   "mainsize": 14,
                   "mainweight": "bold",
                   "subfont": null,
                   "subsize": 11,
                   "subweight": "bolditalic"
                }
             ]
          }
       ],
       "parameters": [
          {
             "prompt": "Please enter a start date",
             "value": "10/1/2024",
             "type": "calendar",
             "contentvar": "@a1",
             "expression ": null
          },
          {
             "prompt": "Please enter an end date",
             "value": "NOW()",
             "type": "calendar",
             "contentvar": "@a2",
             "expression ": null
          },
          {
             "prompt": "Enter a user name",
             "value": "Current User",
             "type": "text",
             "contentvar": "@a3",
             "expression ": null
          },
          {
             "prompt": "Select Program Filter",
             "value": null,
             "type": "checkbox",
             "contentvar": "@a4",
             "expression ": "SELECT * FROM JobProgram WHERE Active = 1"
          },
          {
             "prompt": "Select a Manager name",
             "value": null,
             "type": "list",
             "contentvar": "@a5",
             "expression": "exec GetManagerList"
          }
       ],
       "content": [
          {
             "type": "default",
             "code": "SELECT * FROM Table1 Where (CurDate Between @a1 AND @a2) AND Program=@a4",
             "formatting": [
                {
                   "font": null,
                   "size": 12,
                   "weight": null
                }
             ]
          },
          {
             "type": banded,
             "code": "SELECT * FROM Table2 WHERE CurrentUser=@a3 AND MgrID=@a5",
             "formatting": [
                {
                   "font": null,
                   "size": 12,
                   "weight": null
                }
             ]
          }
       ],
       "footer": [
          {
             "main": "test footer",
             "sub": null,
             "formatting": [
                {
                   "mainfont": null,
                   "mainsize": 8,
                   "mainweight": "italic",
                   "subfont": null,
                   "subsize": 6,
                   "subweight": null
                }
             ]
          }
       ]
    }


The model contains four text properties for the title, description, creator, and date created of the report and four primary objects. The four objects are, 
* Header
* Parameters
* Content
* Footer

Within each primary object there can be multiple properties. 


### a. Header and Footer
Header and Footer objects are similar and contain a Main, Sub, and Formatting property. The Formatting property is an object that contains properties for supporting the Font, Size, and Weight. 


    {
       "title": "Sample Report",
       "description": "This is a sample report.",
       "creator": "Some Guy",
       "datecreated": null,
       "header": [
          {
             "main": "Sample Report",
             "sub": null
             "formatting": [
                {
                   "mainfont": null,
                   "mainsize": 14,
                   "mainweight": "bold",
                   "subfont": null,
                   "subsize": 11,
                   "subweight": "bolditalic"
                }
             ]
          }
       ]
    }
    

### b. Parameters
The Parameters object is an array of user filtering parameters. These are the parameters displayed to the user for them to select how the report is to be filtered. The filters can be as few or as many as necessary to satisfy the needs of the specific report. There are five elements in the array, 
* Prompt
* Value
* Type
* ContentVar
* Expression

example parameters section

    "parameters": [
      {
         "prompt": "Please enter a start date",
         "value": "10/1/2024",
         "type": "calendar",
         "contentvar": "@a1",
         "expression ": null
      }
    ]

For any array element that is not in use for the specific report, the value should be Null and the reporting platform interpreter should handle the Null value accordingly. The Prompt contains a value of the prompt that is to be displayed to the user. The Value can prepopulate the filtering field with a value that is specified at design time. The type indicates the type of field to be displayed for the filtering. The example JSON code above contains four types, Calendar, Text, Checkbox, and List. Each platform’s generic reporting object interpreter implements the necessary type according to the capabilities of that platform and other types can be added as necessary. For example, a Calendar type might be a textbox control with a Calendar picker control next to it. The Text type would be a simple textbox that may or may not include a default value. A Checkbox type could be a single checkbox control to represent a Boolean or could be an array of checkbox controls. The List type could be represented as a listbox control or a combobox control, whichever is appropriate for the platform interpreting the report object. 
Next, the ContentVar array element is the unique value the filtering content should replace in the reporting Content object which will be described later. Lastly, the Expression element is the query necessary to populate the filtering options. If the parameter type is a list, then the Expression would be the query necessary to fill the list. If the parameter type is a checkbox, then the Expression could be the query to populate the values of a checkbox array.

### c. Content
The Content object contains an array of report content types and queries. The array contains three elements, Type, Code, and Formatting. 


    "content": [
      {
         "type": "default",
         "code": "SELECT * FROM Table1 Where (CurDate Between @a1 AND @a2) AND Program=@a4",
         "formatting": [
            {
               "font": null,
               "size": 12,
               "weight": null
            }
         ]
      }
    ],

Type is used to determine how that portion of the content is to be displayed. The values can be as few or as many as necessary as determined by the needs of the report. A Type with a Null value should be interpreted by the reporting platform as the default display method as determined by the platform specifics. The Code element is the query code necessary for that section of the report and can be a complete Select statement or a call to a stored procedure. 
The ContentVar value, described in the parameters object, should be contained as part of the query or command string. The report object interpreter should replace the unique value with the results entered by the user when selecting their filtering options as represented in the example above. The formatting element is an array with elements for Font, Size, and Weight, used to determine how that section of the report is to be formatted. 

### d. Technical Details and Error Handling
There may be some scenarios where a particular JSON object is missing from the OROM. The reporting object interpreter should have a default mode for dealing with these instances within each of the primary objects of the OROM. There also maybe instances where a reporting object contains elements that the reporting object interpreter does not support, or which results in no valid data being returned to the user. In those instances, the reporting object interpreter should display error messages that help determine the problem with the report object, i.e.; If an error occurs due to something in the parameters object then an error message should be displayed to the user after the report is selected but before the filtering options can be inputted.  If the error occurs after the user has enter their filtering options and the resultant report produces no valid data, then an error message should be displayed to the user.

### e. Parameter Validation
Valid parameter types need to be established. For the parameters object, the current list of valid types are,
* Text
* Calendar
* Checkbox
* List

For the content object, the current list of valid types are,

* Default
* Banded

Other types can be defined during this review process as seen fit.


## 4. Benefits of Solution:
Although difficult to quantify, OROM could improve the speed of developing new reports by over 50% which would equate to a substantial cost savings, also reducing the cost of maintaining reports into the future. Since the object model is generic, it’s possible that a platform specific, report generator maintenance feature, could be developed and added to any future application development project to improve the speed of adding reports to those projects. Thereby reducing the time to develop and cost of adding reports to those new applications.

For the cost and time spent adding new reports to any existing applications, this approach could be implemented in those existing applications to improve their reporting capabilities as well. Which would ultimately reduce the cost of adding and maintaining reports in those existing applications going forward.

OROM produces reports that are self-contained and transferable between platforms. This leads to a common approach to all reports across an entire organization and an easier learning curve for getting other team members to add reports in existing or future platforms. Any team member that knows how to create a JSON object can quickly learn to create new or modify existing report objects, and any newly defined platform can support all existing report objects that have been previously defined. Thereby saving time and reducing costs. This also adds consistency to reporting across an application, requiring less of a “re-creating the wheel” mentality. Finally, this allows for new report objects to be added to existing platforms without the need to re-compile an existing application. Reports could be added to an existing application through a normal administrative maintenance feature.


## 5. Alternatives:
_DO NOTHING_

Reporting can continue down the current path, which means all reports continue to be designed for the specific needs and capabilities of the application and report content. Leading to each developer creating their own style and reducing consistency throughout the organization.

_TBD._


## 6. Summary:
OROM could provide substantial cost savings and benefits by reducing the cost to implement new reports and the time it takes to edit existing reports. By using a common reporting object model, all applications developed could share common libraries and components, allowing new team members to be able to support multiple existing projects easily. Since implementing the OROM would remove the need to recompile applications when adding new reports, this would reduce the involvement of the development team by allowing users to create reports on their own, further reducing the cost to the organization.
