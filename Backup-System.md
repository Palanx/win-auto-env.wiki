## Json Config Format
The `backup-system-config.json` contains a base path where the backups will be created, and a collection of configs to create backups and restore them:
- `backups-location`:Where the backups will be created.
- `drive-letters-backup-config`: Drive Letters backup config.
  - `enabled`*[bool]*: If this config is used or not.
  - `name`*[string]*: Name of the *'thing'* that the backup is created for.
  - `backup-script`*[string]*: Path of the script used to create the backup.
  - `backup-requires-admin`*[bool]*: If the script to execute to create the backup must be executed as Admin or User.
  - `restore-script`*[string]*: Path of the script used to restore the backup.
  - `restore-requires-admin`*[bool]*: If the script to execute to restore the backup must be executed as Admin or User.
  - `backup-location-name`*[string]*: If the backup generates only one file, this is the name of that file, if it's not the case, it's the name of the 
- `backups-configs`: Collection of backup configs.
  - `enabled`*[bool]*: If this config is used or not.
  - `name`*[string]*: Name of the *'thing'* that the backup is created for.
  - `backup-script`*[string]*: Path of the script used to create the backup.
  - `backup-requires-admin`*[bool]*: If the script to execute to create the backup must be executed as Admin or User.
  - `restore-script`*[string]*: Path of the script used to restore the backup.
  - `restore-requires-admin`*[bool]*: If the script to execute to restore the backup must be executed as Admin or User.
  - `backup-location-name`*[string]*: If the backup generates only one file, this is the name of that file, if it's not the case, it's the name of the folder where the backups will be created.
  - `extra-parameters`*[object]* **(optional)**: This object is passed as parameter to the backup/restore scripts.