## File Upload

1) Choose an xml file

XML files exported from JIRA are used for analysis and further training

2) Marking the Areas of Testing

If there’s no need to mark the areas of testing for bug reports, keep the default mode.

[[/images/Analytical_tab/Marking_Test_Areas_yes.png|Marking_Test_Areas_yes]]

If it’s necessary to mark the areas of testing for the bugs, choose the marking mode

[[/images/Analytical_tab/Marking_Test_Areas_no.png|Marking_Test_Areas_no]]

Then, enter the areas of testing and the rules defining what they comprise. The semi-automated marking is currently performed via the Components field marking. 

[[/images/Analytical_tab/Areas_of_testing.png|Areas_of_testing]]

Here’s an example of entering a rule for defining an area of testing:
Area1=component11|component12,Area2=component21|component22

The areas are separated by commas, no spaces. After the ‘equals’ sign, the components are separated by ‘|’, no spaces.

3) Press the Submit button

File upload may take some time. This is due to the calculation of various indicators. 

## Working with Uploaded Files

When the file is uploaded, a notification of a successful upload will appear.

[[/images/Analytical_tab/Submit.png|Submit]]

The analytical tab looks like this:

[[/images/Analytical_tab/Analysis_Tab.png|Analysis_Tab]]

## The Filter Panel

[[/images/Analytical_tab/Filter_panel.png|Filter_panel]]

The filtering is performed against the following fields 

| Filtration Field | Notes |
| --- | --- |
| Summary | Search by entered symbols |
| Status | Selection from the list |
| Project name | Selection from the list |
| Priority | Selection from the list |
| Resolution | Selection from the list |
| Components | Separation by comma |
| Labels | Separation by comma |
| Description | Search by entered symbols |
| Count of comments | The range limits are indicated (i.e. to and from). If the lower/higher limit is not filled in, then the limit range is indicated in relation to the other known limit value, e.g. lower/higher than the known limit value. |
| Count of attachments| The range limits are indicated (i.e. to and from). If the lower/higher limit is not filled in, then the limit range is indicated in relation to the other known limit value, e.g. lower/higher than the known limit value. |
| Created | The range limits are indicated (i.e. to and from). If the lower/higher limit is not filled in, then the limit range is indicated in relation to the other known limit value, e.g. lower/higher than the known limit value. |
| Resolved | The range limits are indicated (i.e. to and from). If the lower/higher limit is not filled in, then the limit range is indicated in relation to the other known limit value, e.g. lower/higher than the known limit value. |
| Time to Resolve (TTR) | The range limits are indicated (i.e. to and from). If the lower/higher limit is not filled in, then the limit range is indicated in relation to the other known limit value, e.g. lower/higher than the known limit value. |


After entering the filter values, press Apply.

[[/images/Analytical_tab/Apply.png|Apply]]

For entering new filters, first press Reset Filter

## Text Analysis Panel

The top of the most frequent (most frequently used) **terms** is built **based on the initially uploaded selection.**

[[/images/Analytical_tab/Most_freq_terms.png|Most_freq_terms]]

The extended list is made available by pressing the ‘More’ button

[[/images/Analytical_tab/Most_freq_terms_more.png|Most_freq_terms_more]]

The top list the most significant **terms** is built **based on the initially uploaded selection and the chosen category.** In the current version, such a category implies the values of the Priority or the Resolution fields. Building a new list of top terms for a new category may take some time. 

[[/images/Analytical_tab/Most_sign_terms.png|Most_sign_terms]]

Example: the top list of the most significant terms for the Critical Priority

[[/images/Analytical_tab/most_sign_terms_crit.png|most_sign_terms_crit]]
