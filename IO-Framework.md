IO framework contains the methods that allow:
- To convert passed `Dataframew` to `csv` file in a full range: 

`csv_file_to_dataframe(new_filepath)`

- To convert passed `Dataframew` to `csv` file in a specified range: 

`csv_file_to_dataframe_date_selection(filepath, start_date, end_date)`

- To send the data from `csv` file to `InfluxDB`: 

`csv_file_to_db(new_csv_file_name, measurement_to_use)`

- To get the data from `InfluxDB` into `csv` file: 

`data_to_csv_file(db_query)`

In order to connect to database IO framework uses parameters for connection specified in `/resources/db_config.py`. Those are by default:

`host = 'localhost' if os.environ.get('TRAVIS') == 'TRUE' else 'ec2-34-211-57-101.us-west-2.compute.amazonaws.com'    
port = 8086 if os.environ.get('TRAVIS') == 'TRUE' else 8086    
username = 'root'   
password = 'root'   `