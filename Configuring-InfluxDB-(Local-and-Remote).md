In order to configure a local or remote connection to an Influx Database, modify the following file:
* For IO Framework: CPacket-Common-Modules/resources/db_config.py
* For Generator: Generator/resources/db_config.py
* For Predictor: Predictor/predictor_resources/db_config.py

## Local

Set the parameters as follows:
* host = 'localhost
* port = 8086
* username = 'root'
* password = 'root'

## Remote

Set the parameters as follows:
* host = 'ec2-34-211-57-101.us-west-2.compute.amazonaws.com'
* port = 8086
* username = 'root'
* password = 'root'
