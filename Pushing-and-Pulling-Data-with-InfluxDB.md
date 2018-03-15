IO framework contains `InfluxDBConnector` that allows you to connect with your InfluxDB. 
For that, you should have parameters, such as `host`, `port`, `username`, `password` and `database`. By default those are defined in `db_config.py` except `database` which is set by default in connector to be `None`.

## File:
**db_connector.py**

## Methods:
* **create_database(database)**: Create a new database in InfluxDB.
* **delete_database(database)**: Delete a database from InfluxDB.
* **list_databases()**: Get the list of databases in InfluxDB.
* **list_measurements()**: Get the list of measurements in database in InfluxDB.
* **write_points(dataframe, measurement)**: Write to multiple time series names.
* **query(query_string)** Send a query to InfluxDB into a DataFrame.