The **SET** command is used to send configuration or commands to an SNMP
agent. The contents will include a list of [OIDs](/OID "wikilink") and
values to be assigned to those OIDs.

The expected returned [PDU](/PDU "wikilink") will be a
[RESPONSE](/RESPONSE "wikilink"), although a
[REPORT](/REPORT "wikilink") may be issued as well in certain
[SNMPv3](/SNMPv3 "wikilink") circumstances.

If an error occurs during the processing of the request, then the
[RESPONSE](/RESPONSE "wikilink") will contain an error code along with
an *index* number of the OID that caused the problem.