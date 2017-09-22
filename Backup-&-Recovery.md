Passwords are stored in _/etc/pta_

Related scripts are stored within project folder in _/backup_

### Backup
`backup.sh <sys-abbr.>`
(Executed as root or with sudo to enable pw-files to be read.)

Generates a mysqldump and pushes it as .tgz via ftps to the backup-server.

### Recovery
`restore.sh <sys-abbr.>`
(Executed as root or with sudo to enable pw-files to be read.)

Pulls .tgzs from backup-server, unpacks and imports it via _mysql_ into containers db.

### Automation
cron job