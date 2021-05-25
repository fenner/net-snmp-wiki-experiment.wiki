Although [snmpwalk](/snmpwalk "wikilink") can be used to retrieve the
contents of a table, it will list the results for each column in turn.
This is not how most people would naturally expect to see a table
displayed, which is where [`snmptable`](/snmptable "wikilink") comes in.

## Basic Example

The `snmptable` command retrieves the contents of an SNMP table, and
displays it in the usual manner - one row at a time:

`  % `**`snmptable`` ``-v`` ``2c`` ``-c`` ``demopublic`` ``-Os`` ``test.net-snmp.org`` ``sysORTable`**
`  SNMP table: sysORTable`
`    `<I>`sysORID`</I>`                                         `<I>`sysORDescr`</I>`   `<I>`sysORUpTime`</I>
`    snmpMIB                The Mib module for SNMPv2 entities.  0:0:00:00.82`
`      ifMIB   generic objects for network interface sub-layers  0:0:00:00.81`
`         ip            The MIB module for managing IP and ICMP  0:0:00:00.83`
`     udpMIB    The MIB module for managing UDP implementations  0:0:00:00.82`

The headings for the table columns (and the name of the table itself)
can be omitted using the `-Ch` flag.

## Wide Tables

This particular table only has a few columns (and the description
strings shown here have been deliberately shortened). In practise, the
output for many tables can be too wide to be handled sensibly.

Fortunately, `snmptable` can apply a maximum width to the output,
splitting the table into several chunks if necessary:

`  % snmptable -v 2c -c demopublic -Os `**`-Cw`` ``70`**` test.net-snmp.org sysORTable`
`  SNMP table: sysORTable`
`    `<I>`sysORID`</I>`                                         `<I>`sysORDescr`</I>
`    snmpMIB                The Mib module for SNMPv2 entities.`
`      ifMIB   generic objects for network interface sub-layers`
`         ip            The MIB module for managing IP and ICMP`
`     udpMIB    The MIB module for managing UDP implementations`
`  `
`   SNMP table: sysORTable, part 2`
`     `<I>`sysORUpTime`</I>
`    0:0:00:00.82`
`    0:0:00:00.81`
`    0:0:00:00.83`
`    0:0:00:00.82`

## Table Indexes

One thing missing from the tables above, is any indication of the index
values for each row. The earliest MIB tables (and some more recent, but
poorly designed tables) did define the indexes as accessible objects,
which would therefore appear in the `snmptable` output. But current MIB
design has recognised that the index values are included in the instance
OIDs, so it is not necessary to explicitly retrieve them as a separate
column object.

By default, the `snmptable` command ignores these index values, but it
will display them if invoked with the `-Ci` option:

`  % snmptable -v 2c -c demopublic -Os -Cw 70 `**`-Ci`**` test.net-snmp.org sysORTable`
`  SNMP table: sysORTable`
`   `<B><I>`index`</I></B>`    `<I>`sysORID`</I>`                                         `<I>`sysORDescr`</I>
`       `<B>`1`</B>`    snmpMIB                The Mib module for SNMPv2 entities.`
`       `<B>`2`</B>`      ifMIB   generic objects for network interface sub-layers`
`       `<B>`4`</B>`         ip            The MIB module for managing IP and ICMP`
`       `<B>`5`</B>`     udpMIB    The MIB module for managing UDP implementations`
`  `
`   SNMP table: sysORTable, part 2`
`   `<B><I>`index`</I></B>`   `<I>`sysORUpTime`</I>
`       `<B>`1`</B>`  0:0:00:00.82`
`       `<B>`2`</B>`  0:0:00:00.81`
`       `<B>`4`</B>`  0:0:00:00.83`
`       `<B>`5`</B>`  0:0:00:00.82`

Note that the index is listed for each block of a width-limited (and
hence multi-sectioned) table display.

## Holes in Tables

The [snmpgetnext tutorial](/TUT:snmpgetnext "wikilink") includes a
discussion of the idea of "holes" in a table, illustrated by an
(artificially) missing value for `sysORDescr.4`. The `snmptable` command
will handle such holes automatically, filling in any such missing
values:

`  % `**`snmptable`` ``-v`` ``2c`` ``-c`` ``demopublic`` ``-Os`` ``test.net-snmp.org`` ``sysORTable`**
`  SNMP table: sysORTable`
`    `<I>`sysORID`</I>`                                         `<I>`sysORDescr`</I>`   `<I>`sysORUpTime`</I>
`    snmpMIB                The Mib module for SNMPv2 entities.  0:0:00:00.82`
`      ifMIB   generic objects for network interface sub-layers  0:0:00:00.81`
`         ip                                                  ?  0:0:00:00.83`
`     udpMIB    The MIB module for managing UDP implementations  0:0:00:00.82`

## Specifying the Table OID

Unlike the other command line applications
([snmpget](/TUT:snmpget "wikilink"),
[snmpgetnext](/TUT:snmpget "wikilink"),
[snmpwalk](/TUT:snmpwalk "wikilink") etc), `snmptable` can **only** be
used with a MIB table object. If this command is given any other OID
(including the `tableEntry` object, one of the table columns, or a
particular instance within a table), then this will be rejected:

`   % snmptable -v 2c -c demopublic -Os test.net-snmp.org sysOREntry`
`   Was that a table? sysOREntry`
`   % snmptable -v 2c -c demopublic -Os test.net-snmp.org sysORID`
`   Was that a table? sysORID`
`   % snmptable -v 2c -c demopublic -Os test.net-snmp.org sysORID.3`
`   Was that a table? sysORID.3`
`   % snmptable -v 2c -c demopublic -Os test.net-snmp.org system`
`   Was that a table? system`

Also, `snmptable` relies on having the relevant MIB file available (and
loaded), in order to know which columns to retrieve. It is not possible
to run it without this MIB - even if numeric OIDs are used (which would
otherwise be fine):

`   % snmptable -v 2c -c demopublic `**`-m`` ``'`` ``'`**`test.net-snmp.org .1.3.6.1.2.1.1.9`
`   Was that a table? iso.3.6.1.2.1.1.9`
`   % snmptable -v 2c -c demopublic        test.net-snmp.org .1.3.6.1.2.1.1.9`
`   SNMP table: SNMPv2-MIB::sysORTable`
`       `<i>`etc, etc`</i>

<hr>