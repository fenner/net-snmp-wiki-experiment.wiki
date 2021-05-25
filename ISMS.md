The Integrated Security Model for SNMP (**ISMS**) working group was
[chartered](http://www.ietf.org/html.charters/isms-charter.html) with
developing a security infrastructure that used native authentication
mechanisms, rather than relying on a completely independent user base
like [USM](/USM "wikilink") does. The working group has produced
multiple documents defining the resulting solution and architecture. In
particular it has produced:

-   A **Transport Security Model** ([TSM](/TSM "wikilink")) responsible
    for assuring incoming packets were tunnelled properly and outgoing
    packets are sent through the right tunnel. (yes, this is an
    oversimplification...)
-   A [SSH](/SSH "wikilink") transport model that defines how SNMP
    messages should be sent over SSH.
-   A radius document... description missing at the moment.

Also written but not yet approved as a working group document:

-   A [DTLS](/DTLS "wikilink") transport model that defines how SNMP
    messages should be sent over DTLS.