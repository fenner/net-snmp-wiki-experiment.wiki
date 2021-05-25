## Problem

The three libraries libnetsnmpmibs, libnetsnmphelpers and
libnetsnmpagent have circular dependencies instead of what should be a
clean mibs -&gt; helpers -&gt; agent -&gt; main library dependency
chain:

-   libnetsnmpmibs depends on libnetsnmphelpers
-   both of these depend on libnetsnmpagent
-   all 3 of these depend on libnetsnmp

There are only a few problematic calls/functions that violate this
dependency chain:

|                                 |                                        |                                      |                                                    |                                                                             |
|---------------------------------|----------------------------------------|--------------------------------------|----------------------------------------------------|-----------------------------------------------------------------------------|
| Critical dependency             | Symbol/function                        | implementation in ... (under agent/) | caller(s) (under agent/)                           | Comment                                                                     |
| agent -&gt; mibs                | make_tempfile                         | mibgroup/util_funcs.c               | mibgroup/utilities/execute.c:run_shell_command() | fixed in 5.4+ by introducing netsnmp_mktemp                                |
| agent -&gt; helpers             | netsnmp_init_helpers                 | helpers/all_helpers.c               | snmp_vars.c:init_agent()                         | fix by e.g. merging agent and helpers libs (see below)                      |
| agent -&gt; helpers             | netsnmp_register_null                | helpers/null.c                       | agent_registry.c:setup_tree()                    | ditto                                                                       |
| agent -&gt; helpers             | netsnmp_register_null_context       | helpers/null.c                       | agent_registry.c:netsnmp_subtree_load()         | ditto                                                                       |
| agent -&gt; helpers             | netsnmp_register_old_api            | helpers/old_api.c                   | agent_registry.c:register_mib_context()         | ditto                                                                       |
| agent -&gt; helpers             | netsnmp_bulk_to_next_fix_requests | helpers/bulk_to_next.c             | mibgroup/agentx/master.c:agentx_got_response()   | ditto                                                                       |
| agent -&gt; helpers             | netsnmp_get_bulk_to_next_handler  | helpers/bulk_to_next.c             | agent_handler.c:netsnmp_register_handler()      | ditto                                                                       |
| other strange dependencies      |                                        |                                      |                                                    |                                                                             |
| libnetsnmptrapd -&gt; snmptrapd | extern int dropauth                    | apps/snmptrapd.c                     | apps/snmptrapd_handlers.c:print_handler()        | Move 'dropauth' from snmptrapd.c to snmptrapd_handlers.c. Done for MAIN.   |
| libnetsnmptrapd -&gt; snmptrapd | extern int SyslogTrap                  | apps/snmptrapd.c                     | apps/snmptrapd_handlers.c:syslog_handler()       | Move 'SyslogTrap' from snmptrapd.c to snmptrapd_handlers.c. Done for MAIN. |
| libnetsnmptrapd -&gt; snmptrapd | event_input                           | apps/snmptrapd.c                     | apps/snmptrapd_handlers.c:event_handler()        | Drop "-e"/printEventNumbers support altogether. Done for MAIN.              |

## Discussion

Most library layering issues have been solved without any drastic
changes (see below for details). There's just one issue left: the
circular dependency between the agent and helpers lib.

As of May 2010, we seem to have three choices:

-   Merge agent and helpers libraries into one libagent library again.
    Pro: maintain backward-compatibility. Con: agent lib will have
    increased footprint (+50%). Need to keep empty helpers lib around
    which is odd.
-   Remove the netsnmp_init_helpers() call from init_agent() and
    require agent developers to add an explicit call to
    netsnmp_init_helpers() after every call to init_agent(). Pro:
    keep libraries separate. Small change for developers. Con:
    backwards-incompatible change.
-   Clever compiler constructs to check if helpers lib has been loaded
    before agent lib. Con: non-portable (gcc-ism)!! Pro: maintain
    backward-compatibility, keep libraries separate.

The choice under discussion is basically between the first and second
approach, unless somebody can come up with a portable third approach.

## Status

|                                                                                                                                                        |                |                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|----------------------------------------------------------------------------------------------------------|
| what?                                                                                                                                                  | who?           | status?                                                                                                  |
| rework Makefiles to build libnetsnmp, libnetsnmpagent, libnetsnmphelpers and libnetsnmpmibs in that order                                              | tanders        | done for 5.4+                                                                                            |
| duplicate libnetsnmpmibs' make_tempfile as netsnmp_mktemp in libnetsnmp                                                                              | tanders        | done for 5.4+                                                                                            |
| resolve circular dependency between agent and helpers libs (e.g. by merging them)                                                                      | tbd            | TODO (trunk only)                                                                                        |
| fix libnetsnmptrapd-&gt;snmptrapd dependencies by moving integer variables to the library and dropping the event_input code                           | dts12, tanders | done for MAIN                                                                                            |
| rework Makefiles/configure to fullfil internal and external library dependencies correctly (see below)                                                 | tanders        | done (5.4+)                                                                                              |
| link libperl to **libnetsnmpagent** instead of snmpd/snmptrapd. *How to check at configure time whether linking of libperl to a shared library works?* | tanders        | forced for 5.5 (w/o additional configure check, r16529); protected by --enable-as-needed in 5.4 (r16569) |

## Library linking

Here are the details of what library linking dependencies need to be
cleaned up.

<table>
<tbody>
<tr class="odd">
<td><p>shared object/library/binary</p></td>
<td><p>currently linked against</p></td>
<td><p>dependencies to be added/removed</p></td>
<td><p>Comment</p></td>
</tr>
<tr class="even">
<td><p>libnetsnmp.so</p></td>
<td><p>-lcrypto</p></td>
<td><p>ditto</p></td>
<td><p>ok</p></td>
</tr>
<tr class="odd">
<td><p>libnetsnmpagent.so</p></td>
<td><p>-</p></td>
<td><p>-lnetsnmp -lperl</p>
<p>Linking a shared library against libperl turns out to be tricky since existing PERLLDOPTS reference the static DynaLoader.a which isn't always portable.</p></td>
<td><p>r16529 (5.5) + r16569 (5.4.1.c1)</p></td>
</tr>
<tr class="even">
<td><p>libnetsnmphelpers.so</p></td>
<td><p>-</p></td>
<td><p>-lnetsnmpagent -lnetsnmp</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="odd">
<td><p>libnetsnmpmibs.so</p></td>
<td><p>-</p></td>
<td><p>-lnetsnmphelpers -lnetsnmpagent -lnetsnmp</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><p>-ldl -lrpm -lrpmio -lpopt -lz ...</p></td>
<td><p>r16399 (5.4+)</p></td>
</tr>
<tr class="odd">
<td><p>libnetsnmptrapd.so</p></td>
<td><p>-</p></td>
<td><p>-lnetsnmpmibs -lnetsnmp -lperl</p></td>
<td><p>r16419 (5.4+), r16529 (Perl, 5.5)</p></td>
</tr>
<tr class="even">
<td><p>Perl SNMP/SNMP.so</p></td>
<td><p>-lnetsnmp -lcrypto (net-snmp-config --libs)</p></td>
<td><p>remove "-crypto" in "net-snmp-config --libs"</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="odd">
<td><p>Perl NetSNMP/ASN/ASN.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="even">
<td><p>Perl NetSNMP/OID/OID.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="odd">
<td><p>Perl NetSNMP/agent/default_store/default_store.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="even">
<td><p>Perl NetSNMP/default_store/default_store.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="odd">
<td><p>Perl NetSNMP/TrapReceiver/TrapReceiver.so</p></td>
<td><p>-</p></td>
<td><p>-lnetsnmptrapd -lnetsnmpagent -lnetsnmp</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="even">
<td><p>Perl NetSNMP/agent/agent.so</p></td>
<td><p><strong>almost everything</strong></p></td>
<td><p>remove: most external references (dependencies are in libnetsnmpmibs instead)</p></td>
<td><p>fixed for 5.4.1.pre3/5.5</p></td>
</tr>
<tr class="odd">
<td><p>Python netsnmp/client_intf.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>see SNMP.so</p></td>
<td><p>r16419 (5.4+)</p></td>
</tr>
<tr class="even">
<td><p>agent/snmpd</p></td>
<td><p><strong>almost everything</strong></p></td>
<td><p>remove: most external references (incl. Perl; dependencies are in libnetsnmpmibs/libnetsnmpagent instead)</p></td>
<td><p>fixed for 5.4.1.pre3/5.5</p></td>
</tr>
<tr class="odd">
<td><p>apps/snmptrapd</p></td>
<td><p><strong>almost everything</strong></p></td>
<td><p>remove: most external references (incl. Perl; dependencies are in libnetsnmpmibs/libnetsnmpagent instead)</p></td>
<td><p>fixed for 5.4.1.pre3/5.5</p></td>
</tr>
<tr class="even">
<td><p>apps/snmp{get,set,walk,...}</p></td>
<td><p><strong>almost everything</strong></p></td>
<td><p>remove: most external references (not needed at all)</p></td>
<td><p>fixed for 5.4.1.pre2/5.5</p></td>
</tr>
</tbody>
</table>

## References

-   [2006-10-19 \#net-snmp IRC
    log](http://www.net-snmp.org/support/irc/net-snmp.log.2006-10-19.html)
    (starting at 07:12:29)
-   Bug [\#1565496](http://sf.net/support/tracker.php?aid=1565496):
    library layering violation
-   Bug [\#1619827](http://sf.net/support/tracker.php?aid=1619827):
    building with --as-needed is broken
-   perl5-porters thread ["how to best link libperl to a shared
    library?"](http://groups.google.com/group/perl.perl5.porters/browse_thread/thread/ea44bccf8f25696f/beb1ede98e8edea6)