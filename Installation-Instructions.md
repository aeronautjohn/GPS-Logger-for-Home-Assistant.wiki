## Prequisites:

You will need to install the following Add-Ons in Home Assistant:
`AppDaemon`
`MariaDB` (Or another MySQL server source, but these instructions will assume MariaDB)
`phpMyAdmin` (While not required; strongly recommended)

## Installation

1. After installing AppDaemon, navigate to settings -> Add-Ons -> AppDaemon -> Configuration and add `mysql-connector-python` to the Python packages field, then press “save”

2. Using phpMyAdmin, connect to your MariaDB server and create a new database.

3. Locate your AppDaemon Apps folder. By default, it is found at /addon_configs/a0d7b954_appdaemon/apps

4. Add `gps_logger.py` to the apps folder.

5. Edit `apps.yaml` with the following:

```


