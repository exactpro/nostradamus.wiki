## File Upload

1) Choose an xml file

XML files exported from JIRA are used for analysis and further training



2) Marking the Areas of Testing

If there’s no need to mark the areas of testing for bug reports, keep the default mode.


If it’s necessary to mark the areas of testing for the bugs, choose the marking mode

Then, enter the areas of testing and the rules defining what they comprise. The semi-automated marking is currently performed via the Components field marking. 

Here’s an example of entering a rule for defining an area of testing:
Area1=component11|component12,Area2=component21|component22

The areas are separated by commas, no spaces. After the ‘equals’ sign, the components are separated by ‘|’, no spaces.