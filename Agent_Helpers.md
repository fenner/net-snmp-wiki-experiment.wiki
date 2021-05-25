## Net-SNMP Agent Helpers

The Net-SNMP agent library provides several special purpose
[Handlers](/Handlers "wikilink") to reduce the work needed to implement
a MIB module. See the [Agent
Architecture](/Agent_Architecture "wikilink") documentation for details
on how the handler system is implemented within the [Net-SNMP
Agent](/snmpd "wikilink"). The FAQ item ["What's the difference between
the various mib2c configuration files?"](/FAQ:Coding_07 "wikilink")
gives an overview of the major *mib2c-related* helpers. The [the doxygen
generated documentation](http://www.net-snmp.org/dev/agent/modules.html)
for the helpers are also useful documents\]

Here is a list of *all* current helpers, by file name as found in
`agent/helpers/`, organized by type:

|                                                 |
|-------------------------------------------------|
| Handler call flow                               |
| [baby_steps](/baby_steps "wikilink")           |
| [bulk_to_next](/bulk_to_next "wikilink")      |
| [mode_end_call](/mode_end_call "wikilink")    |
| [multiplexer](/multiplexer "wikilink")          |
| [row_merge](/row_merge "wikilink")             |
| [serialize](/serialize "wikilink")              |
| Scalar related                                  |
| [instance](/instance "wikilink")                |
| [scalar](/scalar "wikilink")                    |
| [scalar_group](/scalar_group "wikilink")       |
| Table related                                   |
| [row_merge](/row_merge "wikilink")             |
| [table](/table "wikilink")                      |
| [table_container](/table_container "wikilink") |
| [table_data](/table_data "wikilink")           |
| [table_dataset](/table_dataset "wikilink")     |
| [table_generic](/table_generic "wikilink")     |
| [table_iterator](/table_iterator "wikilink")   |
| [table_row](/table_row "wikilink")             |
| [table_tdata](/table_tdata "wikilink")         |
| Data caching                                    |
| [cache_handler](/cache_handler "wikilink")     |
| [stash_cache](/stash_cache "wikilink")         |
| [stash_to_next](/stash_to_next "wikilink")    |
| Miscellaneous                                   |
| [debug_handler](/debug_handler "wikilink")     |
| [old_api](/old_api "wikilink")                 |
| [read_only](/read_only "wikilink")             |
| [null](/null "wikilink")                        |
| [watcher](/watcher "wikilink")                  |
| Deprecated/Legacy Helpers                       |
| [table_array](/table_array "wikilink")         |