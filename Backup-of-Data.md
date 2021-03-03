There are 3 things which need to be backed up

* Mongodb
* Overleaf Filesystem data
* Redis

In order to produce a consistent backup it is mandatory to stop users from producing new data while the backup process is running.

We advise setting up a maintenance window during which users are unable to edit their projects.

The admin interface `https://sharelatex.example.com/admin` (`Close Editor` tab) provides buttons for closing the editor and disconnecting users. Closing the editor stops users from opening new editor sessions, but keeps existing sessions open. Disconnecting users is happening with a 10 seconds grace period before the page reloads.

You will need to close the editor first, then disconnect all users before starting the backup process.

Once you are done with the backup you will need to restart the sharelatex container to restore editing capability.

## Backup Tips
Backups need to be on a separate server to the one Overleaf running on, ideally in a different location entirely. Running multiple instances of mongodb is also not a backup as it will not prevent against corruption.

## Mongodb
mongodb comes with a tool called [mongodump](https://docs.mongodb.com/manual/reference/program/mongodump/) which will export the dataset in a safe backup format. 

## Filesystem data 
The path where your files are stored is specified in your settings file. This might be: `/var/lib/sharelatex`, copying this directory recursively is needed. rsync is a good tool for the job. 

## Redis
Redis stores user sessions and pending document updates before they are flushed to Mongodb. To backup redis you can copy the RDB file to a secure location.
