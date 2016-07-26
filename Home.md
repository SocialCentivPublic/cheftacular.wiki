# Common Issues and How to Resolve Them

### psql: FATAL:  sorry, too many clients already

This issue will manifest itself as either a message on the crit-infrastructure Slack channel. 

`dbmaster/postgres_alive_staging: psql: FATAL:  sorry, too many clients already`
`

You may all get an error when trying to log into the console app in staging that looks like this:
`"ActiveRecord::ConnectionTimeoutError"`

This problem sometimes occurs when the database fails to restore production data into staging correctly. A common is to do the following:

* Restart the postgre database on staging:

    `cft service postgresql restart -r db`

* Kick off the db restore to the staging db again (note: this command might take a long time to complete)

    `cft backups restore`

* Now it could be there's more to it in which case more investigation might be required by using this command:

    `cft ssh dbmaster`







