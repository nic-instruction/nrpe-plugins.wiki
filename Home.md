# Monitors
## disk
update sda
## Django
  * command line connection to postgres from Django server that requires auth and at least reads from the db.  'update command'
  * python 'check version' command.
  * apache config test apachectl configtest, apache version test (separate from the check http plugin)
  
NFS:
  * Client mount command (fstab), could r/w a file as well

LDAP:
  * Configure existing or build new
  * LDAP Security (test ldap ssl)

Service monitoring:
   * Making sure services are running via ps (monitor for zombies)

Https:
   * Monitor how many days until domain name expires
   * Monitor how many days until ssl cert expires
   * Logging into sites via https.  (Curl)

Make Sure Syslog is writing:
   * (rsyslog)
   * logrotate is running


Postgres DB
  * Posgres is running (ps)
  * script that does an update to a 'test' db
  * Log shipping and replication are functioning





Add:
# 'check_nrpe' command definition
define command{
        command_name check_nrpe
        command_line $USER1$/check_nrpe -H HOSTADDRESS$ -c $ARG1$
}
