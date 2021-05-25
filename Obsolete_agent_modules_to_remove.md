Many agent mib modules have received rewrites over time, and the list
below is a list of replacement modules that may warrant removing the
original ones from the tree.

## Modules to Remove

| Old Module             | New Module                                                  | Consensus to remove? | Comment                                                |
|------------------------|-------------------------------------------------------------|----------------------|--------------------------------------------------------|
| usmStats               | usmStats_5_5                                              | **2013 Nov 18**      | Rename to usmStats when the old one is removed         |
| snmpMPDStats           | snmpMPDStats_5_5                                          | **2013 Nov 18**      | Rename to snmpMPDStats when the old one is removed     |
| snmp_mib              | snmp_mib_5_5                                             | **2013 Nov 18**      | Rename to snmp_mib when the old one is removed        |
| target_counters       | target_counters_5_5                                      | **2013 Nov 18**      | Rename to target_counters when the old one is removed |
| disman/expression/\*   | disman/expr                                                 | **2013 Nov 18**      | Delete superseeded version                             |
| disman/mte\*           | disman/event/                                               | **2013 Nov 18**      |                                                        |
| host/hr_filesys.c     | host/hrh_filesys, hardware/fsys/                           |                      |                                                        |
| host/hr_storage.c     | host/hrh_storage, hardware/fsys/                           |                      |                                                        |
| host/hr_swinst.c      | host/hrSWInstalledTable, host/data_access                  |                      |                                                        |
| host/hr_swrun.c       | host/hrSWRunTable, host/hrRWRunPerfTable, host/data_access |                      |                                                        |
| mibII/ipCidrRouteTable | ip-forward-mib/ipCidrRouteTable                             |                      |                                                        |
| ucd-snmp/memory_\*    | hardware/memory                                             | **2013 Nov 18**      |                                                        |
| ucd-snmp/vmstat_\*    | hardware/cpu/                                               | **2013 Nov 18**      |                                                        |
|                        |                                                             |                      |                                                        |