IO framework contains the methods that allow:

- To connect to `InfluxDB`: `InfluxDBConnector`
- To work with data in `csv` fles and data coming from/to `InfluxDB`: `CsvWriter`
- To setup security groups in EC2 (AWS) instance: `io_framework/list_instances.py`


In order to connect to database IO framework uses parameters for connection specified in `/resources/db_config.py`. Those are by default:

`host = 'localhost' if os.environ.get('TRAVIS') == 'TRUE' else 'ec2-34-211-57-101.us-west-2.compute.amazonaws.com'`

`port = 8086 if os.environ.get('TRAVIS') == 'TRUE' else 8086`

`username = 'root'`

`password = 'root'`

## Related Files:
### csv_writer.py
Contains the class CsvWriter, which works with a DataFrame object that will be converted to a CSV file (Comma Separated Values).  More details on the CsvWriter class [here](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/CsvWriter).

**File location**:
_path/location/here_

### csv_file_to_db.py
**Methods:**
* **csv_file_to_db()**: Implementation function. Reads the given csv file and writes its content to database. _Detail the parameters for this function._
* **write_data()**: Calls csv_file_to_db(). Will be called by CsvWriter.

### csv_to_dataframe.py
**Methods:**
* **csv_to_dataframe()**: Implementation function. Converts a csv file into a dataframe.
* **write_dataframe()**: Calls csv_to_dataframe(). Will be called by CsvWriter.
* **csv_to_dataframe_date_selection()**: Implementation function. Converts a csv file into a dataframe with given date range.
* **read_dataframe_date_selection()**: Calls csv_to_dataframe_date_selection(). Will be called by CsvWriter.
