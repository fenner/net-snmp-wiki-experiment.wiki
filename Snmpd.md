The **snmpd** daemon acts as the central SNMP data repository for a
given host. In it's most typical usage, it listens to port 161 (and
possibly 10161) and:

-   waits for requests to come in and responds to them
-   issues notifications ([TRAPs](/TRAP "wikilink") and
    [INFORMs](/INFORM "wikilink"))
-   is capable of performing some [Self
    Monitoring](/TUT:DisMan_Monitoring "wikilink")

## Configuring snmpd

The [snmpd.conf](/snmpd.conf "wikilink") configuration file takes a huge
wealth of configuration options. One way to get started is to run the
*[snmpconf -g basic_setup](/snmpconf "wikilink")* command.

## Extending snmpd

The Net-SNMP agent is renowned for how easy it is to extend it via
[C-code](/Tutorials#Coding_Tutorials "wikilink"),
[perl](/Tut:Extending_snmpd_using_perl "wikilink") or [shell
scripts](/Tut:Extending_snmpd_using_shell_scripts "wikilink").

## How it works

Internally, the agent's architecture is composed of a primary processing
engine and a bunch of [handlers](/handlers "wikilink") that are
responsible for returning and processing data from sections of the
[MIB](/MIB "wikilink") tree. See the [Agent
Architecture](/Agent_Architecture "wikilink") document for more details
about the internal guts of the agent.