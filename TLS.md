**TLS** stands for "Transport Layer Security" and is a method of
securing TCP and SCTP connections using [X.509](/X.509 "wikilink")
certificates for authenticating both sides of the connection and
dynamically generated integrity protection and encryption session keys.
It is defined in [rfc:5246](/rfc:5246 "wikilink"). It uses
[X.509](/X.509 "wikilink") certificates for authenticating both sides of
the connection.

Net-SNMP 5.6 and above supports [SNMP](/SNMP "wikilink") over TLS
([RFC5953](/rfc:5953 "wikilink")). Instructions for using it can be
found on the [Using DTLS](/Using_DTLS "wikilink") page and the tutorial
for using it with the test server can be found at [Using
TLS](/TUT:Using_TLS "wikilink").

For lossy networks where TCP does not perform well, consider using
[DTLS](/DTLS "wikilink") instead.