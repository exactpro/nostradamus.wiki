The Settings menu helps users to configure the application data in order to perform better data analysis.  
The menu has two sections:
1) Analysis & Training
2) QA Metrics

Each section has configuration fields which are related to the particular page.

---

### Analysis & Training
#### Filter
Users are able to add new and/or edit the existing fields which will be used for filtering on the [Analysis & Training](https://github.com/exactpro/nostradamus/wiki/Analysis-&-Training) page.  
There are several filtering types available to choose from:
- string - for text fields
- drop-down - for drop-down fields
- numeric - for numeric range fields
- date - for date range fields

#### Training
The Training configuration aims to set up the data which the application will use to learn.

`Mark Up Source` and `Mark Up Entities` can be used to configure specific areas of testing in order to train the application.

`Mark Up Source` is a source of data to be marked up using the `Mark Up Entities` data.  
`Mark Up Entities` is a group of fields consisting of the following elements:
- `Area of Testing` - the name of your area of testing
- `Entities` - the elements that are related to a particular area of testing

`Bug Resolution` is a group of resolutions that the application will use to learn.

---

### QA Metrics
#### Filter
Users are able to add new and/or edit the existing fields which will be used for filtering on the [QA Metrics](https://github.com/exactpro/nostradamus/wiki/QA-Metrics) page.  
There are several filtering types available to choose from:
- string - for text fields
- drop-down - for drop-down fields
- numeric - for numerical range fields
- date - for date range fields

#### Predictions
The configuration of the predictions table columns.
