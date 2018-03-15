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
* **file.py**: describe what the file does here.
    * **File location**: _path/location/here_
