Hints tips and notes for Net-SNMP on Macintosh computers, including
MacOS X.

Starting with MacOS X, Apple has included the Net-SNMP agent with their
MacOS.

## Configuration

Configuration for MacOS should follow the same procedure as just about
any other UNIX-like installation. There is an excellent article on using
Net-SNMP's snmpconf tool on MacOS X
[here](http://macenterprise.org/content/view/329/77/).

## Compiling from scratch

See
[README.osX](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/README.osX?view=markup).
Note that starting with 10.5, Apple's binary provides additional
information above and beyond what the standard Net-SNMP agent provides.
So unless you need a specific feature that they do not provide, you
might want to stick with their binary. Of course, it's easy to install
both, so you can compare available data.

## External Articles

-   [Configuring
    Net-SNMP](http://macenterprise.org/content/view/329/77/) for recent
    versions OS X.
-   [A Primer to SNMP on Mac OS X 10.5 and Mac OS X 10.5
    Server](http://www.bynkii.com/archives/2007/12/a_primer_to_snmp_on_mac_os_x_1.html)
-   [Apple kbase](http://docs.info.apple.com/article.html?artnum=107012)
    article on SNMP for 10.1.