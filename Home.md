# Monitors
## disk
update sda
## Django
  * command line connection to postgres from Django server that requires auth and at least reads from the db.  'update command' -Yolman
  * python 'check version' command. -Yolman
  * apache config test apachectl configtest, apache version test (separate from the check http plugin) -Yolman
  
NFS:
  * Client mount command (fstab), could r/w a file as well -Grant

LDAP:
  * Configure existing or build new -Fadil
  * LDAP Security (test ldap ssl) -Fadil

Service monitoring:
   * Making sure services are running via ps (monitor for zombies) -Jason

Https:
   * Monitor how many days until domain name expires - Ali
   * Monitor how many days until ssl cert expires - Ali
   * Logging into sites via https.  (Curl)

Make Sure Syslog is writing:
   * (rsyslog) -Jason
   * logrotate is running -Grant


Postgres DB
  * Posgres is running (ps) - Jonathan
  * script that does an update to a 'test' db - Jonnathan
  * Log shipping and replication are functioning





Add:
# 'check_nrpe' command definition
define command{
        command_name check_nrpe
        command_line $USER1$/check_nrpe -H HOSTADDRESS$ -c $ARG1$
}
