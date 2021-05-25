The mib2c [integer watch configuration
file](http://net-snmp.git.sourceforge.net/git/gitweb.cgi?p=net-snmp/net-snmp;a=blob_plain;f=local/mib2c.int_watch.conf;hb=HEAD)
generates a handler for each scalar object. This is useful for providing
access to existing values in your code. The handler automatically
handles read and write access to the object, and you don't need to write
any more code. If you need to restrict the values in some way (i.e. only
allow certain values to be set), then this is not the handler for you,
and you should look into the [scalar
configuration](/TUT:mib2c_scalar "wikilink") configuration/handler.