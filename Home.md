Welcome to the CPacket-Common-Modules wiki!

These modules contain a sharable functionality required both by [Traffic Predictor](https://github.com/CpacketCapstonePSU2017/Predictor/wiki) and [Traffic Generator](https://github.com/CpacketCapstonePSU2017/Generator/wiki).

## Modules:
_List all the modules (all the other pages linked to in this wiki)_
* [**io_framework**](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/IO-Framework)
* [**csv_fill_data_gaps.py**](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/Description-of-the-Fill-Data-Gaps-Method)
* [**InfluxDB configuration**](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/Configuring-InfluxDB-(Local-and-Remote)) and [**use**](https://github.com/CpacketCapstonePSU2017/CPacket-Common-Modules/wiki/Pushing-and-Pulling-Data-with-InfluxDB)


## EC2 methods
Contained in the file **list_instances.py**:
* `list_instances()` - Currently prints id, private ip, public ip of each ec2 instance.
* `list_security_groups()` - Lists all the security groups.
* `create_security_group()` - Creates a security group with given ip permissions.

## Resources
* `config.py`: Contains `RESOURCES_DIR` pointing to `resources` folder.

* `db_config.py`: Contains InfluxDB credentials. Local for Travis CI, remote otherwise.