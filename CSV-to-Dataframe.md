The `csv_to_dataframe` function corrects the CSV file it is passed in. Since the CSV file has a header that doesn’t contain any information needed for data processing, the function will trim the headers off of the CSV before calling the pandas function `read_csv`. The `read_csv` function will use the trimmed data to create the pandas `Dataframe`.

## **References:**
`pandas.read_csv(copyfilepath, header, names, usecols ,nrows)`: Used to put data in the CSV into the pandas dataframe.# 
`os.remove(filepath)`: Used to remove temporary CSV files.

## **Sample Code:**
`csv_to_dataframe(new_filepath="foobar.csv", new_row_start=0, new_row_end=None, delete=False, usecols=[0, 1])`

