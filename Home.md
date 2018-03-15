Welcome to the CPacket-Common-Modules wiki!

These modules contain a sharable functionality required both by [Traffic Predictor](https://github.com/CpacketCapstonePSU2017/Predictor/wiki) and [Traffic Generator](https://github.com/CpacketCapstonePSU2017/Generator/wiki).

## Modules:
_List all the modules (all the other pages linked to in this wiki)_
* [**io_framework**](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/IO-Framework)

_These folders need to be put in separate pages with the subject they correspond to.  For example, any IO Framework folder should go in the IO Framework page._

### `/dist_functions/`

`class Stats` - a simple function for distributions


### `/io_framework/`


_this section should be deleted, as most of it is already detailed in the csv writer wiki page.  Any parts that are not described in that wiki should be put into that wiki instead of here._
#### `csw_writer.py`

`class CsvWriter` -     This class works with DataFrame object that will be converted to a CSV file (Comma Separated Values).

* `data_to_csv_file()` - Writes the new CSV file from scratch using the data that comes from database.
* `csv_file_to_db()` -  Wrapper. Read the given csv file and write its content to database.
* `csv_file_to_dataframe()` - Wrapper. Convert a csv file into a dataframe.
* `csv_file_to_dataframe_date_selection()` - Wrapper. Convert a csv file into a dataframe with given date range.

#### `csv_file_to_db.py`

* `csv_file_to_db()` - Implementation. Read the given csv file and write its content to database.
* `write_data()` - Calls `csv_file_to_db()`. Will be called by `CsvWriter`.

#### `csv_to_dataframe.py`
* `csv_to_dataframe()` - Implementation. Convert a csv file into a dataframe.
* `write_dataframe()` - Calls `csv_to_dataframe()`. Will be called by `CsvWriter`.
* `csv_to_dataframe_date_selection()` - Implementation. Convert a csv file into a dataframe with given date range.
* `read_dataframe_date_selection()` - Calls `csv_to_dataframe_date_selection()`. Will be called by `CsvWriter`.

_These functions should be described in the "Reference" section of the fill data gaps wiki page._
#### `csv_fill_data_gaps.py`
This file includes methods that can be used to correct data gaps in timeseries datasets with a per 15 min timestamp
interval. For a full description click [here](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/Description-Of-The-Fill-Data-Gaps-Method)
* `fill_data_gaps()` - fill the data gaps by taking the mean of the surrounding datapoints

#### `list_instances.py`
* `list_instances()` - Currently prints id, private ip, public ip of each ec2 instance.
* `list_security_groups()` - Lists all the security groups.
* `create_security_group()` - Creates a security group with given ip permissions.


### `/io_framework/db_connector`

#### `db_connector.py`

`class InfluxDBConnector` - used to connect to InfluxDB by using API
* `create_database()` - Create a new database in InfluxDB.
* `delete_database()` - Delete a database from InfluxDB.
* `list_databases()` - Get the list of databases in InfluxDB.
* `list_measurements()` - Get the list of measurements in database in InfluxDB.
* `write_points()` - Write points to database with a specific measurement.
* `query()` - Send a query to database.


### `/resources/`

#### `config.py`
Contains `RESOURCES_DIR` pointing to `resources` folder.

#### `db_config.py`
Contains InfluxDB credentials. Local for Travis CI, remote otherwise.