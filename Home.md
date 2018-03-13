Welcome to the CPacket-Common-Modules wiki!

This modules contains a sharable functionality required both by Traffic Predictor and Traffic Generator.

### `/dist_functions/`

`class Stats` - a simple function for distributions

### `/io_framework/`

#### `/csw_writer.py`

`class CsvWriter` -     This class works with DataFrame object that will be convertedTo a CSV file (Comma Separated Values).

* `data_to_csv_file()` - Writes the new CSV file from scratch using the data that comes from database.
* `csv_file_to_db()` -  Wrapper. Read the given csv file and write its content to database.
* `csv_file_to_dataframe()` - Wrapper. Convert a csv file into a dataframe.
* `csv_file_to_dataframe_date_selection()` - Wrapper. Convert a csv file into a dataframe with given date range.

#### `csv_file_to_db.py`

* `csv_file_to_db()` - Implementation. Read the given csv file and write its content to database.
* `write_data()` - Calls `csv_file_to_db()`. Will be called by `CsvWriter`.