A **TRAP** is a one-way communication, and is one of two types of
[notifications](/notification "wikilink") that can be delivered over
SNMP. An entity that receives a **TRAP** does not acknowledge that it
has received it (like [snmptrapd](/snmptrapd "wikilink"), and thus it is
not possible for the sender to be assured that the *TRAP* successfully
made it to the destination. Because of this, the usage of
[INFORMs](/INFORM "wikilink") are recommended instead.

## TRAP Versions

SNMPv1 actually had a more complex **TRAP** definition that included a
number of parameters.

In SNMPv2c, the TRAPv2 [PDU](/PDU "wikilink") was defined which is
significantly simpler and matches the on-the-wire format of the other
protocol operations.