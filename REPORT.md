A **REPORT** operation is an indication of some core SNMP communication
error or bootstrapping response. It is most typically handled internally
to the SNMP stack and most end-users and even application developers
don't need to know about it. Example REPORTs include the
[USM](/USM "wikilink")'s usage of reports to indicate *notInTimeWindow*
and *incorrectSecurityEngineID* issues.