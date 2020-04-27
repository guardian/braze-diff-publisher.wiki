# What is braze-diff-publisher?
A software tool for synchronising [Braze](https://www.braze.com/product), our Campaign Management Tool (CMT), with customer attributes stored in our Single Customer View (SCV) data store.

# Why do we need it?
Braze doesn't include a Data Management Platform and has been developed around a model of individual apps pushing events directly into Braze.  Because the Guardian has multiple sources of data and a central repository for customer information, we wanted to be able to populate Braze custom attributes based on our existing data sources.

# What does it actually do?
The braze-diff-publisher runs at regular intervals, comparing the [custom attributes](https://www.braze.com/docs/user_guide/data_and_analytics/custom_data/custom_attributes/) in our Braze App Groups with those in our SCV and uploading the differences to Braze.  Essentially it makes our view of Guardian customers in Braze match the latest data we have, so that we can communicate more accurately and effectively with our customers. 

# How does it work?
[Read more...](How-does-diff-publisher-work%3F)