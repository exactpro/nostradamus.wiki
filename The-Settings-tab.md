[[/images/Settings/menu.png|menu]]

The work of this mode is devoted to defining settings.

[[/images/Settings/Settings.png|Settings]]

**Mandatory Fields**

The first unit includes Mandatory Fields. These bug report fields can not be changed. The table describes the names of fields and their types.

[[/images/Settings/Mandatory_fields.png|Mandatory_fields]]

**Special Fields**

In order to add fields which are not mandatory, you can use the special fields unit. Click the _+_ button to add a field.

[[/images/Settings/Special_fields.png|Special_fields]]

The GUI name is the name that will be displayed in the Nostradamus GUI. The XML name is the name that is used for this field in the uploaded file. 
There are several types of fields that can be used.

| Type name | Type description |
| --- | --- |
|text|This type of attribute represents a whole matching string.|
|text1|This type of attribute represents a matching substring.|
|text2|This type of attribute represents several matching substrings.|
|number|This type of attribute represents a floating-point number.|
|categorical|This type of attribute represents a fixed set of nominal values.|
|bool|This type of attribute represents a boolean value, i.e. 0 or 1.|
|date|This type of attribute represents a date.|

Example: piece of XML file

    <customfield id="customfield_12311940" >
        <customfieldname>Rank</customfieldname>
        <customfieldvalues>
            <customfieldvalue>1|hystrb:</customfieldvalue>
        </customfieldvalues>
    </customfield>

|GUI name|XML name|Type|
| --- | --- | --- |
|BugRank|Rank|Categorical|

**Marking the Areas of Testing**

If there’s no need to mark the areas of testing for bug reports, keep the default mode.

The _Name_ column is used for entering the name of the area of testing. You can enter the components that describe your area in the _Area of testing_ column.

The **+** button is used for adding a new area. The **X** button is used for removing an area. 

[[/images/Settings/AoT1.png|AoT1]]

[[/images/Settings/AoT2.png|AoT2]]

**Axes for significant words**


In the _REFERRING TO_ unit, you can set the fields, according to which significant words are calculated.

[[/images/Settings/Referring_to.png|Referring_to]]

**Resolution Settings**


In the _RESOLUTION SETTINGS FOR SINGLE MODE_ unit, you can set values of the Resolution field, according to which predictions are calculated and displayed as Resolution pie charts.

[[/images/Settings/Res_set.png|Res_set]]


**Table Settings for Multiple Mode**


Table settings are presented in this unit. This table describes what kind of details will be displayed in the GUI in the event of multiple predictions.

[[/images/Settings/Table.png|Table]]


