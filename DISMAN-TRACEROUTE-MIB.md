The [DISMAN](/DISMAN "wikilink") WG produced a [MIB](/MIB "wikilink")
for performing remote traceroutes from a remote device. This MIB was
entitled the DISMAN-TRACEROUTE-MIB.

## Net-SNMP Implementation Notes

These modules work, but:

`- They are Linux only`
`- Rows must be created with rowStatus createAndWait before they are populated`
`- Agent must run as root`
`- Agent is blocked while tests run`
`- Data format for InetAddress objects is wrong. It is ASCII, not binary`
`  (making it easier to use from the command line, but ...)`