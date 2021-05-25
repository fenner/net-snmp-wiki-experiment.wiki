SNMP, at its core, allows a management station to treat its network as a
distributed database of health and configuration information (and much
more). It's an [IETF](/IETF "wikilink") standardized protocol and
"should" work the same way across every implementation. Even the data
that can be retrieved and manipulated via SNMP is standardized in
[TUT:MIBs](/TUT:MIBs "wikilink") so conversing with one host about, for
example, its routing table can be done in the same way regardless of
which vendor created the device being spoken to.

SNMP stands for "Simple Network Management Protocol". The protocol is
"simple" (but not necessarily its implementation) as it contains only a
few important operations. These operations are functionally:

<table>
<tbody>
<tr class="odd">
<td><p>GET</p></td>
<td><p>Retrieve data from a network node</p></td>
</tr>
<tr class="even">
<td><p>GETNEXT</p></td>
<td><p>Retrieve the next element from a network node<br />
(more on this later)</p></td>
</tr>
<tr class="odd">
<td><p>SET</p></td>
<td><p>Send configuration or control commands to a network node</p></td>
</tr>
<tr class="even">
<td><p>TRAP</p></td>
<td><p>A network node can send a notification to the management station</p></td>
</tr>
<tr class="odd">
<td><p>INFORM</p></td>
<td><p>An acknowledged trap (network nodes can try and send it again if no acknowledgement is received)</p></td>
</tr>
</tbody>
</table>