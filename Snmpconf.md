1.  syslocation bhwon.pyroworks.co.kr No.1
2.  syscontact Root &lt;bhwon@pyroworks.co.kr&gt; (configure
    /etc/snmp/snmp.local.conf)

<!-- -->

1.  Example output of snmpwalk:
2.  % snmpwalk -v 1 localhost -c public system
3.  system.sysDescr.0 = "SunOS name sun4c"
4.  system.sysObjectID.0 = OID: enterprises.ucdavis.ucdSnmpAgent.sunos4
5.  system.sysUpTime.0 = Timeticks: (595637548) 68 days, 22:32:55
6.  system.sysContact.0 = "Me &lt;me@somewhere.org&gt;"
7.  system.sysName.0 = "name"
8.  system.sysLocation.0 = "Right here, right now."
9.  system.sysServices.0 = 72