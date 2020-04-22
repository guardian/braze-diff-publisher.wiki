Diff Publisher forms part of the process of updating Braze with custom attributes.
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

Having more than one Staging table allows Diff Publisher to be run as and when different data sources become available, rather than assembling multiple sources, which may have different landing times, in the same table.

We refer to the processing of each of these independent data sources as a Swimlane.

### Export Table
Braze Exporter exports the User Attributes and Custom Attributes for every customer in Braze, see [Braze Documentation](https://www.braze.com/docs/api/objects_filters/user_attributes_object/), via the following steps:
1. Braze Exporter calls the [/users/export/segment](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment/) Braze API endpoint to export attributes to an S3 Bucket in JSON format.
1. Braze calls a callback endpoint in API Gateway when the export is complete.
1. Braze Exporter converts the JSON files into the export database table.

If we had uploaded the above staging tables to Braze, the export table would look like the example below:
[[images/export-table.png]]


/users/track
/users/delete


Dynamic Execution
[[images/diff-pub-dynamic-execution.png]]
