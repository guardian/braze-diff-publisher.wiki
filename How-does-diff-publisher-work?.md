Diff Publisher is part of the process of populating Braze with custom attributes.  

Custom attributes allow us to store customer information that goes beyond standard contact details, such as details of a customer's subscriptions.  We use Braze's `external_id` field as the key to identify each customer.

When diff publisher runs, it identifies the changes made to the attributes since the last time they were uploaded to Braze and uploads only the differences.

The advantages of identifying and uploading only the differences are:
* Performance and cost of cloud services.  It would take much longer to upload all the custom attributes that we now have.  Apart from the inconvenient delay, our cloud provider would also charge us more in processing and data transfer fees.
* Braze charges a fee for ['data points'](https://www.braze.com/docs/user_guide/onboarding_with_braze/data_points/#data-points).  An account has an initial allocation of data points and you can pay to add more.  Uploading the whole set of attributes every day, we were on track to use up the allocation.

The procedure for populating Braze with the latest attributes is: 
* Braze Exporter fetches a snapshot of current attributes from Braze and writes to the Export table - typically a SQL database table.
* Staging tables - again typically SQL DB tables - are populated with the attribute values, for each customer, that we want to see in Braze.
* Diff Publisher compares the attributes in the Staging tables with the Export table and uploads the differences to Braze.
[[images/diff-pub-overview.png]]

### Staging Tables
Diff Publisher supports one or more Staging tables that hold the customers and attributes that we wish to publish to Braze.  Each table must have:
* an `external_id` column (string), which should have a non-personally-identifiable unique value for each customer.
* one or more attribute columns (number, string, boolean or array)

In the example below we have three tables.  Table A contains two [User Profile fields](https://www.braze.com/docs/api/objects_filters/user_attributes_object#braze-user-profile-fields) and two [Custom Attributes](https://www.braze.com/docs/api/objects_filters/user_attributes_object#custom-attribute-data-types).  Tables B & C each contain two custom attributes.
[[images/staging-tables.png]]

Having more than one Staging table allows Diff Publisher to be run as and when different data sources become available.  We refer to the processing of each of these independent data sources as a Swimlane.

Using Swimlanes allows diff publisher to tolerate faults and delays in individual data sources without affecting others.  For example imagine that Staging Table B depends on data source X which is available at 2am, and Staging Table C depends on data source Y, which is available at 3am.

Table B can be created as soon as X is available at 2am and the diff publisher for Swimlane B could run immediately after that.  If source Y were late, or failed, it would not affect Swimlane B.  However, if B & C were combined into the one table, the writing process could not start until 3am when both X and Y are available.  Also, faults in either source would prevent the combined table being written.  

### Export Table
Braze Exporter exports the User Attributes and Custom Attributes for every customer in Braze, see [Braze Documentation](https://www.braze.com/docs/api/objects_filters/user_attributes_object/), via the following steps:
1. Braze Exporter calls the [/users/export/segment](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment/) Braze API endpoint to export attributes to an S3 Bucket in JSON format.
1. Braze calls a callback endpoint in API Gateway when the export is complete, which flags that the JSON files are available in S3.
1. Braze Exporter converts the JSON files into the export database table.

If we had uploaded the above staging tables to Braze, the export table would look like the example below:
[[images/export-table.png]]

### The Differ
The Differ element of the diff publisher is responsible for finding the differences between the Staging Table and Export Table for each Swimlane, looking for export column names which match those of the staging table.

It produces three lists of records for three types of differences:
* Additions - these are records which exist in the Staging table, but not in the Export table, i.e. the external_id is not not found in the Export table.
* Changes - these are records where the external id exists in both the Staging and Export tables, but some of the attribute values are different.
* Deletions - these are records which exist in the Export table, but not in the Staging table, i.e. the external_id is not not found in the Staging table.

The Differ is designed as a "plug-in", so that the Diff Publisher can support multiple data backends.  At the time of writing we have an `AthenaDiffer` that compares the tables using Amazon Athena SQL queries.

### The Publisher
The Publisher element of the Diff Publisher is responsible for uploading the additions, changes and deletions to Braze.

It uses the Braze API endpoints:
* [/users/track](https://www.braze.com/docs/api/endpoints/user_data/post_user_track/) - for additions and changes
* [/users/delete](https://www.braze.com/docs/api/endpoints/user_data/post_user_delete/) - for deletions

### Execution
The Diff Publisher implementation in AWS uses the Step Function service to execute a State Machine.  Execution is broken into steps because updating Braze daily, even for a single Swimlane, can take longer than the AWS Lambda execution limit of 15 minutes.

The first step is the Discrepancies Check, which counts the differences between what is in Braze and the Staging Table(s).  This step can be configured to check all Swimlanes or just one.  It reports, for each requested Swimlane, the number of additions, changes and deletions.

[[images/diff-pub-dynamic-execution.png]]

The next step is to schedule a 'batch' of Lambdas to run for each swimlane that requires additions, changes or deletions to be made.  The batching strategy ensure that any Lambdas called will run for less than 15 minutes and that the whole process complete within 15-20 minutes irrespective of the number of changes.

Each batch of lambdas, representing one swimlane, is made up of one or more 'pages' of updates.  Where the number of updates is large and likely to exceed the 15 minute limit, the staging table is split into 'pages' that can be processed individually by multiple lambdas in parallel.

In the diagram above, the Identity and Contributions swimlanes have fewer updates, so they can be updated using one Lambda call each.  The Web Behaviour swimlanes has a large number of updates, so the data is split into three pages and three lambda calls are made.

Once the execution has been planned for all required swimlanes, the Lambdas are all called at the same time, but may not execute immediately.  In the state machine there is a configurable limit on how many Lambdas can be run in parallel (currently set to 4).  This is important to protect the database backend from being overloaded.  Rather like a thread pool, Lambdas will be put in a queue if this limit is reached and wait for an available slot.