CsvWriter is the class that allows to work with the data and transform it to `csv` file from `Dataframe`.
It also allows to work with data in `InfluxDB`.
It contains methods such as: 

- To convert passed `Dataframe` to `csv` file in a full range: 

`csv_file_to_dataframe(new_filepath)`

- To convert passed `Dataframew` to `csv` file in a specified range: 

`csv_file_to_dataframe_date_selection(filepath, start_date, end_date)`

- To send the data from `csv` file to `InfluxDB`: 

`csv_file_to_db(new_csv_file_name, measurement_to_use)`

- To get the data from `InfluxDB` into `csv` file: 

`data_to_csv_file(db_query)`


It uses the files in `resources` folder. So, if you want to write data to database from some `csv` file make sure to put it there. And vice versa, all the data you request from `InfluxDB` will be stored in `resources` folder.

## How to use
You can create an instance of `CsvWriter` just by doing:

`self._data_writer = CsvWriter(host=db_config.host, port=db_config.port, username=db_config.username,
                                 password=db_config.password, database=your_database)`

Make sure to use database credentials stored in `db_config.py`.