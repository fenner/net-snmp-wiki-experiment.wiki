Here are some links to net-snmp extensions and net-snmp-based software:

## C modules

-   [SNMP agent for PostgreSQL](http://pgfoundry.org/projects/pgsnmpd)
-   [802.11
    interface](http://www.liacs.nl/~herbertb/projects/studprojects/tmoerlan/):
    Net-SNMP mib modules in C (Leiden Institute of Advanced Computer
    Science, NL)

## dlmod modules

-   [mod-apache-snmp](http://mod-apache-snmp.sourceforge.net/english/docs.htm):
    monitor Apache2 with SNMP (implementing APACHE2-MIB)
-   [mod_statistics](http://sourceforge.net/projects/apachestatistics):
    different approach monitoring Apache2 (expanding APACHE2-MIB)
-   [Jasmin](http://www.ibr.cs.tu-bs.de/projects/jasmin/README.html): an
    implementation of the IETF Script MIB (RFC3165) for Java as the
    scripting language
-   [Ramon](http://savannah.nongnu.org/projects/ramon/): a RMON2 Network
    Monitoring Agent (RFC-2021)
-   [HP Insight Management Agents for
    Servers](http://search.hp.com/query.html?lang=eng&qp=%2Burl%3Asupport&qt=Insight+Management+Agents&la=en&hps=Support&ctry=us&submit.x=0&submit.y=0&hpn=return+to+Support&hpl=1&hpa=http%3A//wwss1pro.compaq.com/support/contact_compaq/index.asp):
    dlmod module implementing HP private MIBs for HP servers
-   [Net-SNMP module for
    LVS](http://kb.linuxvirtualserver.org/wiki/Net-SNMP-LVS-Module)
-   [Linux software RAID
    monitoring](http://www.gkminix.de/software/swraid.tar.gz)

## AgentX

-   [VMware ESX server 2.0 SNMP
    agent](http://www.vmware.com/support/esx2/doc/esx20admin_snmp_server.html)
    (using AgentX, commercial)
-   [OpenHPI SNMP Subagent](http://www.openhpi.org/) (AgentX,
    implemented based on mib2c.array-user.conf)
-   [Net-SNMP Subagent for NFSv3
    stats](http://www.macdee.net/perl/nfsstats/) (AgentX, implemented in
    Perl)
-   [agentX implementation for GNU
    Guile](http://github.com/rixed/guile-agentx) (scheme subagent)
-   [Net-SNMP subagent, can be used/configured to provide arbitrary data
    via SNMP](https://github.com/sergevs/net-snmp-subagent-shell/wiki)
    (AgentX, support MIB, implemented in Perl)

## Perl sub-agent

-   [MySQL
    monitoring](http://mysqldump.azundris.com/archives/63-Sysadmins-Nightly-Mental-Pain-SNMP.html)
-   [Bind9 Statistics (New
    Format)](http://www.l3jane.net/wiki/factory:b9agent_en)
-   [APC UPS monitoring](http://github.com/jirutka/apcupsd-snmp) for
    UPSes without built-in SNMP support

## pass scripts

-   [Bacula SNMP subagent](http://www.bayour.com/bacula-snmp/):
    perl-based net-snmp "pass" extension for the Bacula backup tool

## pass persist scripts

-   [Solaris
    kstat.pl](http://sourceforge.net/mailarchive/forum.php?thread_id=30126723&forum_id=4959)
    (by Jean-Sebastien Morisset)
-   [Postfix Mail
    stats](http://netilium.org/~mad/technotes/postfixstat/)
-   [OSSP snmpdx](http://www.ossp.org/pkg/tool/snmpdx/) (framework for
    Perl-based agent extensions using pass/pass_persist)
-   [Python pass persist
    script](http://dreness.com/wikimedia/index.php?title=Net_SNMP)

## exec / extend scripts

-   [BIND9
    statistics](http://www.packetmischief.ca/network/monitoring/bind9/)
-   [Linux Disk IO](http://forums.cacti.net/about12742.html)
-   [Extending Net-SNMP's
    snmpd](http://sysadvent.blogspot.com/2008/12/day-4-extending-net-snmps-snmpd.html)
-   [Nagios SNMP tools](http://www.logix.cz/michal/devel/nagios/)
-   [The Many Uses of Net-SNMP](http://www.adventuresinoss.com/?p=1147)

## proxy

-   [Squid SNMP support](http://www.squid-cache.org/SNMP/): using
    "proxy" (what else, it's Squid ;-))
-   [Combining Net-SNMP and SUNWmasf on
    Solaris](http://www.kilala.nl/Sysadmin/SNMP-sun.php)

## other

-   [LuaSNMP](http://luasnmp.luaforge.net/) Lua bindings for net-snmp
    (client apps)