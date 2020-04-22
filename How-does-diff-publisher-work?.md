Diff Publisher forms part of the process of updating Braze with custom attributes.
* Braze Exporter fetches a snapshot of current attributes from Braze and writes to the Export table - typically a SQL database table.
* Staging tables - again typically SQL DB tables - are populated with the attribute values, for each customer, that we want to see in Braze.
* **Diff Publisher** compares the attributes in the Staging tables with the Export table and uploads the differences to Braze.
[[images/diff-pub-overview.png]]

Export Table

Staging Tables

/users/track
/users/delete

Swimlanes - different data available at different times

Dynamic Execution
[[images/diff-pub-dynamic-execution.png]]
