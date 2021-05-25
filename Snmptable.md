**snmptable** requests all the data in a table below a given top-level
table [OID](/OID "wikilink"). It is useful for displaying a table in a
human-readable fashion, rather than a linear list produced by tools like
[snmpwalk](/snmpwalk "wikilink").

## Example Usage

`snmptable -v 1 -c demopublic test.net-snmp.org sysORTable`
`SNMP table: SNMPv2-MIB::sysORTable`
` `
`                                        sysORID                                      sysORDescr  sysORUpTime`
`                            SNMPv2-MIB::snmpMIB              The MIB module for SNMPv2 entities 0:0:00:00.00`
`        SNMP-VIEW-BASED-ACM-MIB::vacmBasicGroup       View-based Access Control Model for SNMP. 0:0:00:00.01`
`          SNMP-MPD-MIB::snmpMPDMIBObjects.3.1.1 The MIB for Message Processing and Dispatching. 0:0:00:00.01`
`       SNMP-USER-BASED-SM-MIB::usmMIBCompliance The MIB for Message Processing and Dispatching. 0:0:00:00.01`
` SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance           The SNMP Management Architecture MIB. 0:0:00:00.01`