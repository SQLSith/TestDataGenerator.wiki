This project is a SQL only test data generator, which I originally built to support my own work, but decided to make available for others. This build is compatible with SQL 2012 onwards.

## Types of Test Data
Test data can be generated in several ways, and covers both individual value and bulk data generation. Different methods of generation are identifiable based on the following schemas:
<br>

| Schema | Description |
| --- | --- |
| SingleValue | This collection of procedures and scalar value functions will randomly generate a single value. |
| BulkValue | This collection of procedures can be used to generate a record set of up to 10000 values. |
| Fountain | This collection of procedures can be used to return the next available value from a list of possible values. This is useful when an even spread of values, as opposed to strictly random values, is required. |
| BulkFountain | This collection of procedures can be used to return a record set of up to 10000 values, starting the next available value from a list of possible values. This is useful when an even spread of values, as opposed to strictly random values, is required. If the number of values required exceeds the number of available values, then values are recycled. |
| Composite | This collection of procedures is based on combinations of individual test data procedures which I have found useful, and are included mainly for demonstrative purposes. |
