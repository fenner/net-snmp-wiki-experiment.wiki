**The contents of this page is auto-generated from
local/minimalist/feature-makedocs; do not edit by hand (changes will be
lost)**

Details of the feature marking system and how it is used can be found at
[Feature Marking and
Selection](/Feature_Marking_and_Selection "wikilink")

# libnetsnmp

## callbacks_all

-   provided in file:
    [snmplib/callback.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/callback.c?view=markup)
-   Children:
    -   callback_count
        -   provided in file:
            [snmplib/callback.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/callback.c?view=markup)
    -   callback_list
        -   provided in file:
            [snmplib/callback.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/callback.c?view=markup)

## check_varbind_all

-   provided in file:
    [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
-   Children:
    -   check_vb_oid
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
        -   required in file:
            [agent/mibgroup/disman/event/mteTriggerTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerDeltaTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerDeltaTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventSetTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventSetTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventNotificationTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventNotificationTable.c?view=markup),
            [agent/mibgroup/disman/event/mteObjectsTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteObjectsTable.c?view=markup),
            [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup)
    -   check_vb_range
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
    -   check_vb_rowstatus_with_storagetype
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-mib/data_access/ipaddress_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/data_access/ipaddress_linux.c?view=markup)
    -   check_vb_size_range
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
    -   check_vb_storagetype
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
        -   required in file:
            [agent/mibgroup/agent/nsVacmAccessTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsVacmAccessTable.c?view=markup)
    -   check_vb_type_and_max_size
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup),
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
        -   required in file:
            [agent/mibgroup/agent/nsVacmAccessTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsVacmAccessTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerExistenceTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerExistenceTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerBooleanTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerBooleanTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerThresholdTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerThresholdTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventSetTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventSetTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventNotificationTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventNotificationTable.c?view=markup),
            [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup),
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup),
            [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup)
    -   check_vb_uint
        -   provided in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
        -   required in file:
            [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup)

## container_all

-   provided in file:
    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
-   Children:
    -   container_compare
        -   provided in file:
            [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
        -   Children:
            -   container_compare_int32
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
            -   container_compare_long
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
            -   container_compare_mem
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
            -   container_compare_uint32
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
            -   container_compare_ulong
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
            -   container_ncompare_cstring
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
    -   container_factories
        -   provided in file:
            [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
        -   Children:
            -   container_find_factory
                -   provided in file:
                    [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
    -   container_types
        -   provided in file:
            [snmplib/container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container.c?view=markup)
        -   Children:
            -   container_directory
                -   provided in file:
                    [snmplib/dir_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/dir_utils.c?view=markup)
            -   container_fifo
                -   provided in file:
                    [snmplib/container_list_ssll.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_list_ssll.c?view=markup)
            -   container_iterator
                -   provided in file:
                    [snmplib/container_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_iterator.c?view=markup)
            -   container_lifo
                -   provided in file:
                    [snmplib/container_list_ssll.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_list_ssll.c?view=markup)
                -   required in file:
                    [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_data_access.c?view=markup),
                    [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_data_access.c?view=markup)
            -   container_linked_list
                -   provided in file:
                    [snmplib/container_list_ssll.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_list_ssll.c?view=markup)
                -   required in file:
                    [agent/mibgroup/if-mib/ifTable/ifTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_data_access.c?view=markup),
                    [snmplib/container_list_ssll.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_list_ssll.c?view=markup)
            -   container_null
                -   provided in file:
                    [snmplib/container_null.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/container_null.c?view=markup)

## data_list_all

-   provided in file:
    [snmplib/data_list.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/data_list.c?view=markup)
-   Children:
    -   data_list_add_data
        -   provided in file:
            [snmplib/data_list.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/data_list.c?view=markup)
    -   data_list_get_list_node
        -   provided in file:
            [snmplib/data_list.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/data_list.c?view=markup)

## default_store_all

-   provided in file:
    [snmplib/default_store.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/default_store.c?view=markup)
-   Children:
    -   default_store_void
        -   provided in file:
            [snmplib/default_store.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/default_store.c?view=markup)

## fd_event_manager

-   provided in file:
    [snmplib/fd_event_manager.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/fd_event_manager.c?view=markup)
-   required in file:
    [agent/mibgroup/if-mib/data_access/interface_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/data_access/interface_linux.c?view=markup)

## file_utils_all

-   provided in file:
    [snmplib/file_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/file_utils.c?view=markup)
-   Children:
    -   file_close
        -   provided in file:
            [snmplib/file_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/file_utils.c?view=markup)
    -   file_utils
        -   provided in file:
            [snmplib/file_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/file_utils.c?view=markup)
        -   required in file:
            [snmplib/text_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/text_utils.c?view=markup)

## logging_all

-   provided in file:
    [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
-   wanted in file:
    [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
-   Children:
    -   logging_external
        -   provided in file:
            [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
        -   required in file:
            [agent/mibgroup/agent/nsLogging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsLogging.c?view=markup)
    -   logging_file
        -   provided in file:
            [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
        -   wanted in file:
            [agent/snmpd.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmpd.c?view=markup)
    -   logging_stdio
        -   provided in file:
            [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
        -   wanted in file:
            [agent/snmpd.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmpd.c?view=markup)
    -   logging_syslog
        -   provided in file:
            [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)
        -   wanted in file:
            [agent/snmpd.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmpd.c?view=markup)

## mib_strings_all

-   provided in file:
    [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)
-   Children:
    -   mib_snprint
        -   provided in file:
            [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)
    -   mib_snprint_description
        -   provided in file:
            [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)
    -   mib_snprint_variable
        -   provided in file:
            [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)
    -   mib_string_conversions
        -   provided in file:
            [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)
    -   print_mib
        -   provided in file:
            [snmplib/mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/mib.c?view=markup)

## oid_stash_all

-   provided in file:
    [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
-   Children:
    -   oid_stash
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
        -   required in file:
            [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup),
            [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
    -   oid_stash_add_data
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
        -   required in file:
            [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
    -   oid_stash_get_data
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
        -   required in file:
            [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
    -   oid_stash_iterate
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
    -   oid_stash_no_free
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)
    -   oid_stash_store_all
        -   provided in file:
            [snmplib/oid_stash.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/oid_stash.c?view=markup)

## read_config_all

-   provided in file:
    [snmplib/read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/read_config.c?view=markup)
-   Children:
    -   unregister_app_config_handler
        -   provided in file:
            [snmplib/read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/read_config.c?view=markup)
        -   required in file:
            [agent/agent_read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_read_config.c?view=markup)

## snmp_api

-   provided in file:
    [snmplib/snmp_api.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_api.c?view=markup)
-   Children:
    -   oid_is_subtree
        -   provided in file:
            [snmplib/snmp_api.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_api.c?view=markup)

## snmp_client_all

-   provided in file:
    [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)
-   Children:
    -   query_set_default_session
        -   provided in file:
            [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)
        -   required in file:
            [agent/mibgroup/utilities/iquery.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/utilities/iquery.c?view=markup)
    -   snmp_reset_var_types
        -   provided in file:
            [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)
        -   required in file:
            [apps/agentxtrap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/apps/agentxtrap.c?view=markup)
    -   snmp_split_pdu
        -   provided in file:
            [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)
        -   required in file:
            [apps/agentxtrap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/apps/agentxtrap.c?view=markup)

## snmp_enum_all

-   provided in file:
    [snmplib/snmp_enum.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_enum.c?view=markup)
-   Children:
    -   se_find_free_value_in_slist
        -   provided in file:
            [snmplib/snmp_enum.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_enum.c?view=markup)
        -   required in file:
            [agent/mibgroup/host/hr_filesys.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/hr_filesys.c?view=markup)
    -   snmp_enum_clear
        -   provided in file:
            [snmplib/snmp_enum.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_enum.c?view=markup)
    -   snmp_enum_store_list
        -   provided in file:
            [snmplib/snmp_enum.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_enum.c?view=markup)
    -   snmp_enum_store_slist
        -   provided in file:
            [snmplib/snmp_enum.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_enum.c?view=markup)

## snmp_tc_all

-   provided in file:
    [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)
-   Children:
    -   check_rowstatus_with_storagetype_transition
        -   provided in file:
            [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)
        -   required in file:
            [snmplib/check_varbind.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/check_varbind.c?view=markup)
    -   check_storage_transition
        -   provided in file:
            [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)
        -   required in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable.c?view=markup),
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable.c?view=markup)
    -   ctime_to_timet
        -   provided in file:
            [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)
        -   required in file:
            [agent/mibgroup/host/hr_filesys.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/hr_filesys.c?view=markup)
    -   date_n_time
        -   provided in file:
            [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)
        -   required in file:
            [agent/mibgroup/notification-log-mib/notification_log.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/notification-log-mib/notification_log.c?view=markup),
            [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup),
            [agent/mibgroup/host/hr_filesys.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/hr_filesys.c?view=markup),
            [agent/mibgroup/host/hr_system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/hr_system.c?view=markup),
            [agent/mibgroup/host/data_access/swinst_rpm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swinst_rpm.c?view=markup)

## statistics

-   provided in file:
    [snmplib/snmp_api.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_api.c?view=markup)
-   required in file:
    [agent/helpers/snmp_get_statistic.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/snmp_get_statistic.c?view=markup)

## system_all

-   provided in file:
    [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)
-   Children:
    -   calculate_sectime_diff
        -   provided in file:
            [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master_admin.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master_admin.c?view=markup)
    -   user_information
        -   provided in file:
            [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/agentx_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/agentx_config.c?view=markup)
        -   Children:
            -   str_to_gid
                -   provided in file:
                    [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)
            -   str_to_uid
                -   provided in file:
                    [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)

## text_utils

-   provided in file:
    [snmplib/text_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/text_utils.c?view=markup),
    [snmplib/text_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/text_utils.c?view=markup)
-   required in file:
    [agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c?view=markup)

## tools_all

-   provided in file:
    [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)
-   Children:
    -   memory_wrappers
        -   provided in file:
            [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)
    -   valgrind
        -   provided in file:
            [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)
        -   Children:
            -   netsnmp_check_definedness
                -   provided in file:
                    [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)

## transport_all

-   provided in file:
    [snmplib/snmp_transport.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_transport.c?view=markup)
-   Children:
    -   tdomain_support
        -   provided in file:
            [snmplib/snmp_transport.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_transport.c?view=markup)
        -   required in file:
            [agent/mibgroup/target/target.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/target/target.c?view=markup)
    -   tdomain_transport_oid
        -   provided in file:
            [snmplib/snmp_transport.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_transport.c?view=markup)
        -   required in file:
            [agent/mibgroup/target/target.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/target/target.c?view=markup)
    -   transport_unix_socket_all
        -   provided in file:
            [snmplib/transports/snmpUnixDomain.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/transports/snmpUnixDomain.c?view=markup)
        -   Children:
            -   unix_socket_paths
                -   provided in file:
                    [snmplib/transports/snmpUnixDomain.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/transports/snmpUnixDomain.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agentx/master.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master.c?view=markup)

## ucd_compatibility

-   provided in file:
    [snmplib/ucd_compat.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/ucd_compat.c?view=markup)

## usm_all

-   provided in file:
    [snmplib/snmpusm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpusm.c?view=markup)
-   Children:
    -   usm_support
        -   provided in file:
            [snmplib/lcd_time.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/lcd_time.c?view=markup),
            [snmplib/keytools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/keytools.c?view=markup),
            [snmplib/scapi.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/scapi.c?view=markup),
            [snmplib/snmpusm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpusm.c?view=markup)
        -   required in file:
            [snmplib/snmpusm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpusm.c?view=markup)
        -   Children:
            -   usm_keytools
                -   provided in file:
                    [snmplib/keytools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/keytools.c?view=markup)
            -   usm_lcd_time
                -   provided in file:
                    [snmplib/lcd_time.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/lcd_time.c?view=markup)
            -   usm_scapi
                -   provided in file:
                    [snmplib/scapi.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/scapi.c?view=markup)

## usm_support

-   provided in file:
    [snmplib/lcd_time.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/lcd_time.c?view=markup),
    [snmplib/keytools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/keytools.c?view=markup),
    [snmplib/scapi.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/scapi.c?view=markup),
    [snmplib/snmpusm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpusm.c?view=markup)
-   required in file:
    [snmplib/snmpusm.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpusm.c?view=markup)
-   Children:
    -   usm_keytools
        -   provided in file:
            [snmplib/keytools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/keytools.c?view=markup)
    -   usm_lcd_time
        -   provided in file:
            [snmplib/lcd_time.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/lcd_time.c?view=markup)
    -   usm_scapi
        -   provided in file:
            [snmplib/scapi.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/scapi.c?view=markup)

# libnetsnmpagent

## agent_debugging_utilities

-   provided in file:
    [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
-   Children:
    -   dump_sess_list
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)

## agent_handler

-   provided in file:
    [agent/agent_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_handler.c?view=markup)
-   Children:
    -   handler_mark_requests_as_delegated
        -   provided in file:
            [agent/agent_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_handler.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/proxy.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/proxy.c?view=markup),
            [agent/mibgroup/agentx/master.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master.c?view=markup)

## agent_index_all

-   provided in file:
    [agent/agent_index.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_index.c?view=markup)
-   Children:
    -   remove_index
        -   provided in file:
            [agent/agent_index.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_index.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master_admin.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master_admin.c?view=markup)

## agent_read_config_all

-   provided in file:
    [agent/agent_read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_read_config.c?view=markup)
-   Children:
    -   snmpd_unregister_config_handler
        -   provided in file:
            [agent/agent_read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_read_config.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/dlmod.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/dlmod.c?view=markup)

## agent_registry_all

-   provided in file:
    [agent/agent_registry.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_registry.c?view=markup)
-   Children:
    -   unregister_mib_table_row
        -   provided in file:
            [agent/agent_registry.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_registry.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master_admin.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master_admin.c?view=markup)

## agent_trap_all

-   provided in file:
    [agent/agent_trap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_trap.c?view=markup)
-   Children:
    -   remove_trap_session
        -   provided in file:
            [agent/agent_trap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_trap.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/subagent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/subagent.c?view=markup)
    -   trap_vars_with_context
        -   provided in file:
            [agent/agent_trap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_trap.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master_admin.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master_admin.c?view=markup)

## mib_helpers

-   provided in file:
    [agent/helpers/all_helpers.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/all_helpers.c?view=markup)
-   Children:
    -   baby_steps
        -   provided in file:
            [agent/helpers/baby_steps.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/baby_steps.c?view=markup),
            [agent/helpers/baby_steps.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/baby_steps.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup),
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup),
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup),
            [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup),
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup),
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup),
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup),
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup),
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   cache_handler
        -   provided in file:
            [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)
        -   Children:
            -   cache_find_by_oid
                -   provided in file:
                    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)
                -   required in file:
                    [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup)
            -   cache_get_head
                -   provided in file:
                    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agent/nsCache.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsCache.c?view=markup)
    -   helper_statistics
        -   provided in file:
            [agent/helpers/snmp_get_statistic.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/snmp_get_statistic.c?view=markup),
            [agent/helpers/snmp_get_statistic.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/snmp_get_statistic.c?view=markup)
        -   required in file:
            [agent/mibgroup/snmpv3/snmpMPDStats_5_5.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/snmpMPDStats_5_5.c?view=markup),
            [agent/mibgroup/snmpv3/usmStats_5_5.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/usmStats_5_5.c?view=markup),
            [agent/mibgroup/mibII/snmp_mib_5_5.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/snmp_mib_5_5.c?view=markup),
            [agent/mibgroup/target/target_counters_5_5.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/target/target_counters_5_5.c?view=markup)
    -   instance
        -   provided in file:
            [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup),
            [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
        -   Children:
            -   long_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_counter32_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_int_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_int_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_long_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_uint_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   read_only_ulong_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_int_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_int_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_long_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_num_file_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
                -   required in file:
                    [agent/mibgroup/ip-mib/ip_scalars.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ip_scalars.c?view=markup)
            -   register_read_only_counter32_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
                -   required in file:
                    [agent/mibgroup/notification-log-mib/notification_log.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/notification-log-mib/notification_log.c?view=markup)
            -   register_read_only_int_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_read_only_long_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_read_only_ulong_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   register_ulong_instance_context
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
                -   required in file:
                    [agent/mibgroup/notification-log-mib/notification_log.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/notification-log-mib/notification_log.c?view=markup)
            -   uint_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
            -   ulong_instance
                -   provided in file:
                    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)
    -   mode_end_call
        -   provided in file:
            [agent/helpers/mode_end_call.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/mode_end_call.c?view=markup),
            [agent/helpers/mode_end_call.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/mode_end_call.c?view=markup)
    -   row_merge_all
        -   provided in file:
            [agent/helpers/row_merge.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/row_merge.c?view=markup)
        -   Children:
            -   register_row_merge
                -   provided in file:
                    [agent/helpers/row_merge.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/row_merge.c?view=markup)
            -   row_merge
                -   provided in file:
                    [agent/helpers/row_merge.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/row_merge.c?view=markup),
                    [agent/helpers/row_merge.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/row_merge.c?view=markup)
                -   required in file:
                    [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup),
                    [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup),
                    [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup),
                    [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup),
                    [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup),
                    [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup),
                    [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup),
                    [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup),
                    [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   stash_cache
        -   provided in file:
            [agent/helpers/stash_cache.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/stash_cache.c?view=markup),
            [agent/helpers/stash_cache.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/stash_cache.c?view=markup)
    -   stash_to_next
        -   provided in file:
            [agent/helpers/stash_to_next.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/stash_to_next.c?view=markup),
            [agent/helpers/stash_to_next.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/stash_to_next.c?view=markup)
    -   table_all
        -   provided in file:
            [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup)
        -   Children:
            -   registration_owns_table_info
                -   provided in file:
                    [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup)
            -   table_build_result
                -   provided in file:
                    [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup)
            -   table_get_or_create_row_stash
                -   provided in file:
                    [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup)
                -   required in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_sparse
                -   provided in file:
                    [agent/helpers/table.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table.c?view=markup)
    -   table_array_all
        -   provided in file:
            [agent/helpers/table_array.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_array.c?view=markup)
        -   Children:
            -   table_array_check_row_status
                -   provided in file:
                    [agent/helpers/table_array.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_array.c?view=markup)
            -   table_array_extract_array_context
                -   provided in file:
                    [agent/helpers/table_array.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_array.c?view=markup)
            -   table_array_find_table_array_handler
                -   provided in file:
                    [agent/helpers/table_array.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_array.c?view=markup)
            -   table_array_register
                -   provided in file:
                    [agent/helpers/table_array.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_array.c?view=markup)
    -   table_container_all
        -   provided in file:
            [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
        -   Children:
            -   table_container
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup),
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
                -   required in file:
                    [agent/mibgroup/mibII/sysORTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/sysORTable.c?view=markup)
            -   table_container_extract
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
            -   table_container_management
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
            -   table_container_replace_row
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
            -   table_container_row_insert
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
                -   required in file:
                    [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup),
                    [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup),
                    [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup),
                    [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup),
                    [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup),
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   table_container_row_remove
                -   provided in file:
                    [agent/helpers/table_container.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_container.c?view=markup)
                -   required in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
    -   table_data_all
        -   provided in file:
            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
        -   Children:
            -   extract_table_row_data
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agent/extend.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/extend.c?view=markup)
            -   insert_table_row
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agent/extend.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/extend.c?view=markup)
            -   register_read_only_table_data
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
            -   table_data
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                -   required in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_data_delete_table
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agent/extend.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/extend.c?view=markup),
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_data_extras
                -   provided in file:
                    [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                -   Children:
                    -   table_data_copy_row
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_create_row
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_create_table
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_remove_delete_row
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_row_count
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_row_operations
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
                    -   table_data_unregister
                        -   provided in file:
                            [agent/helpers/table_data.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_data.c?view=markup)
    -   table_dataset_all
        -   provided in file:
            [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
        -   Children:
            -   delete_table_data_set
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
                -   required in file:
                    [agent/mibgroup/notification-log-mib/notification_log.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/notification-log-mib/notification_log.c?view=markup)
            -   table_data_set_column
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_dataset
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
                -   required in file:
                    [agent/mibgroup/notification-log-mib/notification_log.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/notification-log-mib/notification_log.c?view=markup),
                    [agent/mibgroup/agent/nsTransactionTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsTransactionTable.c?view=markup),
                    [agent/mibgroup/agent/nsModuleTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsModuleTable.c?view=markup)
            -   table_dataset_get_newrow
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_dataset_remove_row
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
            -   table_set_add_indexes
                -   provided in file:
                    [agent/helpers/table_dataset.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_dataset.c?view=markup)
    -   table_iterator_all
        -   provided in file:
            [agent/helpers/table_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_iterator.c?view=markup)
        -   Children:
            -   table_iterator_create_table
                -   provided in file:
                    [agent/helpers/table_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_iterator.c?view=markup)
            -   table_iterator_insert_context
                -   provided in file:
                    [agent/helpers/table_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_iterator.c?view=markup)
                -   required in file:
                    [agent/mibgroup/agent/nsLogging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsLogging.c?view=markup),
                    [agent/mibgroup/agent/nsVacmAccessTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agent/nsVacmAccessTable.c?view=markup)
            -   table_iterator_row_count
                -   provided in file:
                    [agent/helpers/table_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_iterator.c?view=markup)
            -   table_iterator_row_first
                -   provided in file:
                    [agent/helpers/table_iterator.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_iterator.c?view=markup)
    -   table_row_all
        -   provided in file:
            [agent/helpers/table_row.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_row.c?view=markup)
        -   Children:
            -   table_row_extract
                -   provided in file:
                    [agent/helpers/table_row.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_row.c?view=markup)
    -   table_tdata_all
        -   provided in file:
            [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
        -   Children:
            -   table_tdata
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup),
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
                -   required in file:
                    [agent/mibgroup/disman/event/mteTriggerTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteTriggerDeltaTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerDeltaTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteTriggerExistenceTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerExistenceTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteTriggerBooleanTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerBooleanTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteTriggerThresholdTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerThresholdTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteEventTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteEventSetTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventSetTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteEventNotificationTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventNotificationTable.c?view=markup),
                    [agent/mibgroup/disman/event/mteObjectsTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteObjectsTable.c?view=markup),
                    [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup)
            -   tdata_clone_row
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_compare_idx
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_copy_row
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_extract_container
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_replace_row
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_row_count
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
            -   tdata_unregister
                -   provided in file:
                    [agent/helpers/table_tdata.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/table_tdata.c?view=markup)
    -   watcher_all
        -   provided in file:
            [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup),
            [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
        -   Children:
            -   read_only_counter32_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_create_info6
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_int_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_long_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_read_only_int_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
                -   required in file:
                    [agent/mibgroup/mibII/system_mib.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/system_mib.c?view=markup)
            -   watcher_read_only_long_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_read_only_ulong_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_register_timestamp
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
            -   watcher_spinlock
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)
                -   required in file:
                    [agent/mibgroup/mibII/setSerialNo.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/setSerialNo.c?view=markup)
            -   watcher_ulong_scalar
                -   provided in file:
                    [agent/helpers/watcher.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/watcher.c?view=markup)

## snmp_agent

-   provided in file:
    [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
-   Children:
    -   allocate_globalcacheid
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master_admin.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master_admin.c?view=markup)
    -   check_all_requests_error
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup),
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup),
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup),
            [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_interface.c?view=markup),
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup),
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup),
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup),
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup),
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup),
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   check_requests_error
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/helpers/baby_steps.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/baby_steps.c?view=markup)
    -   free_agent_snmp_session_by_session
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/master.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/master.c?view=markup)
    -   request_set_error_idx
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/proxy.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/proxy.c?view=markup)
    -   set_agent_uptime
        -   provided in file:
            [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)
        -   required in file:
            [agent/mibgroup/agentx/client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/client.c?view=markup)

# libnetsnmpmibs

## disman_debugging

-   provided in file:
    [agent/mibgroup/disman/event/mteTrigger.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTrigger.c?view=markup),
    [agent/mibgroup/disman/event/mteEvent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEvent.c?view=markup)

## get_routes

-   provided in file:
    [agent/mibgroup/mibII/var_route.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/var_route.c?view=markup)

## hardware_cpu

-   provided in file:
    [agent/mibgroup/hardware/cpu/cpu.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/cpu/cpu.c?view=markup)
-   Children:
    -   hardware_cpu_copy_stats
        -   provided in file:
            [agent/mibgroup/hardware/cpu/cpu.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/cpu/cpu.c?view=markup)
    -   hardware_cpu_get_byname
        -   provided in file:
            [agent/mibgroup/hardware/cpu/cpu.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/cpu/cpu.c?view=markup)
    -   hardware_cpu_get_cache
        -   provided in file:
            [agent/mibgroup/hardware/cpu/cpu.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/cpu/cpu.c?view=markup)
    -   hardware_cpu_load
        -   provided in file:
            [agent/mibgroup/hardware/cpu/cpu.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/cpu/cpu.c?view=markup)

## header_complex_all

-   provided in file:
    [agent/mibgroup/header_complex.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/header_complex.c?view=markup)
-   Children:
    -   header_complex_free_all
        -   provided in file:
            [agent/mibgroup/header_complex.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/header_complex.c?view=markup)

## iftable_external_access

-   provided in file:
    [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
-   Children:
    -   iftable_container_get
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/if-mib/ifXTable/ifXTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable.c?view=markup)
    -   iftable_container_size
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/if-mib/ifXTable/ifXTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable.c?view=markup)
    -   iftable_registration_get
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
    -   iftable_registration_set
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)

## ifxtable_external_access

-   provided in file:
    [agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifXTable/ifXTable_interface.c?view=markup)
-   Children:
    -   ifxtable_container_get
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
    -   ifxtable_container_size
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
    -   ifxtable_registration_get
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)
    -   ifxtable_registration_set
        -   provided in file:
            [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)

## inetcidrroutetable_external_access

-   provided in file:
    [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup)
-   Children:
    -   inetcidrroutetable_container_get
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable.c?view=markup)
    -   inetcidrroutetable_container_size
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable.c?view=markup)
    -   inetcidrroutetable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup)
    -   inetcidrroutetable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/inetCidrRouteTable/inetCidrRouteTable_interface.c?view=markup)

## inetnettomediatable_external_access

-   provided in file:
    [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup)
-   Children:
    -   inetnettomediatable_container_get
        -   provided in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup)
    -   inetnettomediatable_container_size
        -   provided in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup)
    -   inetnettomediatable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup)
    -   inetnettomediatable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/inetNetToMediaTable/inetNetToMediaTable_interface.c?view=markup)

## ipaddress_common

-   provided in file:
    [agent/mibgroup/ip-mib/data_access/ipaddress_common.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/data_access/ipaddress_common.c?view=markup)
-   Children:
    -   ipaddress_common_copy_utilities
        -   provided in file:
            [agent/mibgroup/ip-mib/data_access/ipaddress_common.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/data_access/ipaddress_common.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_data_access.c?view=markup)

## ipaddresstable_external_access

-   provided in file:
    [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup)
-   Children:
    -   ipaddresstable_container_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressPrefixTable/ipAddressPrefixTable_data_access.c?view=markup)
    -   ipaddresstable_container_size
        -   provided in file:
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup)
    -   ipaddresstable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup)
    -   ipaddresstable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipAddressTable/ipAddressTable_interface.c?view=markup)

## ipcidrroutetable_external_access

-   provided in file:
    [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup)
-   Children:
    -   ipcidrroutetable_container_get
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup)
    -   ipcidrroutetable_container_size
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup)
    -   ipcidrroutetable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup)
    -   ipcidrroutetable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-forward-mib/ipCidrRouteTable/ipCidrRouteTable_interface.c?view=markup)

## ipifstatstable_external_access

-   provided in file:
    [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup)
-   Children:
    -   ipifstatstable_container_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup)
    -   ipifstatstable_container_size
        -   provided in file:
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup)
    -   ipifstatstable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup)
    -   ipifstatstable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipIfStatsTable/ipIfStatsTable_interface.c?view=markup)

## ipsystemstatstable_external_access

-   provided in file:
    [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup)
-   Children:
    -   ipsystemstatstable_container_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup)
    -   ipsystemstatstable_container_size
        -   provided in file:
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup)
    -   ipsystemstatstable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup)
    -   ipsystemstatstable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipSystemStatsTable/ipSystemStatsTable_interface.c?view=markup)

## ipv6scopezoneindextable_external_access

-   provided in file:
    [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup)
-   Children:
    -   ipv6scopezoneindextable_container_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup)
    -   ipv6scopezoneindextable_container_size
        -   provided in file:
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup)
    -   ipv6scopezoneindextable_registration_get
        -   provided in file:
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup)
    -   ipv6scopezoneindextable_registration_set
        -   provided in file:
            [agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/ipv6ScopeZoneIndexTable/ipv6ScopeZoneIndexTable_interface.c?view=markup)

## iquery_all

-   provided in file:
    [agent/mibgroup/utilities/iquery.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/utilities/iquery.c?view=markup)
-   Children:
    -   iquery
        -   provided in file:
            [agent/mibgroup/utilities/iquery.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/utilities/iquery.c?view=markup)
        -   required in file:
            [agent/mibgroup/disman/event/mteTriggerTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerTable.c?view=markup),
            [agent/mibgroup/disman/event/mteTriggerConf.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteTriggerConf.c?view=markup),
            [agent/mibgroup/disman/event/mteEventTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventTable.c?view=markup),
            [agent/mibgroup/disman/event/mteEventConf.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/event/mteEventConf.c?view=markup),
            [agent/mibgroup/disman/schedule/schedCore.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedCore.c?view=markup),
            [agent/mibgroup/disman/schedule/schedConf.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedConf.c?view=markup),
            [agent/mibgroup/disman/schedule/schedTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedTable.c?view=markup)
    -   iquery_community_session
        -   provided in file:
            [agent/mibgroup/utilities/iquery.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/utilities/iquery.c?view=markup)

## linux_ip6_stat_all

-   provided in file:
    [agent/mibgroup/mibII/kernel_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/kernel_linux.c?view=markup)
-   Children:
    -   linux_read_ip6_stat
        -   provided in file:
            [agent/mibgroup/mibII/kernel_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/kernel_linux.c?view=markup)

## snmpengine_all

-   provided in file:
    [agent/mibgroup/snmpv3/snmpEngine.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/snmpEngine.c?view=markup)
-   Children:
    -   register_snmpengine_scalars_context
        -   provided in file:
            [agent/mibgroup/snmpv3/snmpEngine.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/snmpEngine.c?view=markup)
        -   required in file:
            [apps/snmptrapd.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/apps/snmptrapd.c?view=markup)

## snmpnotifyfiltertable_external_access

-   provided in file:
    [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup)
-   Children:
    -   snmpnotifyfiltertable_container_get
        -   provided in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup)
        -   required in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_data_access.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_data_access.c?view=markup)
    -   snmpnotifyfiltertable_container_size
        -   provided in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup)
    -   snmpnotifyfiltertable_registration_get
        -   provided in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup)
    -   snmpnotifyfiltertable_registration_set
        -   provided in file:
            [agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmp-notification-mib/snmpNotifyFilterTable/snmpNotifyFilterTable_interface.c?view=markup)

## software_installed

-   provided in file:
    [agent/mibgroup/host/data_access/swinst.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swinst.c?view=markup)

## software_running

-   provided in file:
    [agent/mibgroup/host/data_access/swrun.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swrun.c?view=markup)
-   Children:
    -   swrun_max_processes
        -   provided in file:
            [agent/mibgroup/host/data_access/swinst.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swinst.c?view=markup),
            [agent/mibgroup/host/data_access/swrun.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swrun.c?view=markup)

## tcpconnectiontable_external_access

-   provided in file:
    [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup)
-   Children:
    -   tcpconnectiontable_container_get
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup)
    -   tcpconnectiontable_container_size
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup)
    -   tcpconnectiontable_registration_get
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup)
    -   tcpconnectiontable_registration_set
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpConnectionTable/tcpConnectionTable_interface.c?view=markup)

## tcplistenertable_external_access

-   provided in file:
    [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup)
-   Children:
    -   tcplistenertable_container_get
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup)
    -   tcplistenertable_container_size
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup)
    -   tcplistenertable_registration_get
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup)
    -   tcplistenertable_registration_set
        -   provided in file:
            [agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/tcp-mib/tcpListenerTable/tcpListenerTable_interface.c?view=markup)

## tcptable_all

-   provided in file:
    [agent/mibgroup/mibII/tcpTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/tcpTable.c?view=markup)
-   Children:
    -   tcp_count_connections
        -   provided in file:
            [agent/mibgroup/mibII/tcpTable.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/mibII/tcpTable.c?view=markup)

## udp_endpoint_all

-   provided in file:
    [agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c?view=markup)
-   Children:
    -   udp_endpoint_writable
        -   provided in file:
            [agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/data_access/udp_endpoint_linux.c?view=markup)

## udp_endpoint_common

-   provided in file:
    [agent/mibgroup/udp-mib/data_access/udp_endpoint_common.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/data_access/udp_endpoint_common.c?view=markup)
-   Children:
    -   udp_endpoint_entry_create
        -   provided in file:
            [agent/mibgroup/udp-mib/data_access/udp_endpoint_common.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/data_access/udp_endpoint_common.c?view=markup)

## udpendpointtable_external_access

-   provided in file:
    [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
-   Children:
    -   udpendpointtable_container_get
        -   provided in file:
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   udpendpointtable_container_size
        -   provided in file:
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   udpendpointtable_registration_get
        -   provided in file:
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)
    -   udpendpointtable_registration_set
        -   provided in file:
            [agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/udp-mib/udpEndpointTable/udpEndpointTable_interface.c?view=markup)

## usmuser_all

-   provided in file:
    [agent/mibgroup/snmpv3/usmUser.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/usmUser.c?view=markup)
-   Children:
    -   init_register_usmuser_context
        -   provided in file:
            [agent/mibgroup/snmpv3/usmUser.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/snmpv3/usmUser.c?view=markup)
        -   required in file:
            [apps/snmptrapd.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/apps/snmptrapd.c?view=markup)

## util_funcs

-   provided in file:
    [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
-   Children:
    -   clear_cache
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/versioninfo.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/versioninfo.c?view=markup)
    -   find_field
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
    -   get_exten_instance
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/pass.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/pass.c?view=markup),
            [agent/mibgroup/ucd-snmp/pass_persist.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/pass_persist.c?view=markup)
    -   internal_mib_table
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
    -   parse_miboid
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
        -   required in file:
            [agent/mibgroup/ucd-snmp/pass.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/pass.c?view=markup),
            [agent/mibgroup/ucd-snmp/pass_persist.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ucd-snmp/pass_persist.c?view=markup)
    -   prefix_info_all
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
        -   Children:
            -   prefix_info
                -   provided in file:
                    [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
                -   required in file:
                    [agent/mibgroup/if-mib/data_access/interface_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/data_access/interface_linux.c?view=markup),
                    [agent/mibgroup/ip-mib/data_access/ipaddress_linux.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/ip-mib/data_access/ipaddress_linux.c?view=markup)
            -   update_prefix_info
                -   provided in file:
                    [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
    -   shell_command
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)
    -   string_append_int
        -   provided in file:
            [agent/mibgroup/util_funcs.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/util_funcs.c?view=markup)

# netsnmp_unused

## addrcache_age

-   provided in file:
    [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)

## agent_remove_list_data

-   provided in file:
    [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)

## agentx_unregister_config_handler

-   provided in file:
    [agent/mibgroup/agentx/agentx_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/agentx/agentx_config.c?view=markup)

## calculate_time_diff

-   provided in file:
    [snmplib/system.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/system.c?view=markup)

## count_indexes

-   provided in file:
    [agent/agent_index.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_index.c?view=markup)

## count_varbinds_of_type

-   provided in file:
    [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)

## find_varind_of_type

-   provided in file:
    [snmplib/snmp_client.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_client.c?view=markup)

## get_enginetime_alarm

-   provided in file:
    [snmplib/snmpv3.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmpv3.c?view=markup)

## get_session_for_oid

-   provided in file:
    [agent/agent_registry.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_registry.c?view=markup)

## hardware_memory

-   provided in file:
    [agent/mibgroup/hardware/memory/hw_mem.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/memory/hw_mem.c?view=markup)
-   Children:
    -   memory_get_cache
        -   provided in file:
            [agent/mibgroup/hardware/memory/hw_mem.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/hardware/memory/hw_mem.c?view=markup)

## ifxtable_shutdown_interface

-   provided in file:
    [agent/mibgroup/if-mib/ifTable/ifTable_interface.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/if-mib/ifTable/ifTable_interface.c?view=markup)

## logging_enable_calllog

-   provided in file:
    [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)

## logging_enable_loghandler

-   provided in file:
    [snmplib/snmp_logging.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_logging.c?view=markup)

## netsnmp_baby_steps_handler_init

-   provided in file:
    [agent/helpers/baby_steps.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/baby_steps.c?view=markup)

## netsnmp_cache_handler_register

-   provided in file:
    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)

## netsnmp_call_next_handler_one_request

-   provided in file:
    [agent/agent_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_handler.c?view=markup)

## netsnmp_dateandtime_set_buf_from_vars

-   provided in file:
    [snmplib/snmp-tc.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp-tc.c?view=markup)

## netsnmp_extract_cache_info

-   provided in file:
    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)

## netsnmp_is_cache_valid

-   provided in file:
    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)

## netsnmp_register_cache_handler

-   provided in file:
    [agent/helpers/cache_handler.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/cache_handler.c?view=markup)

## netsnmp_subtree_compare

-   provided in file:
    [agent/agent_registry.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_registry.c?view=markup)

## parse_add_module_replacement

-   provided in file:
    [snmplib/parse.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/parse.c?view=markup)

## parse_find_node2

-   provided in file:
    [snmplib/parse.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/parse.c?view=markup)

## parse_get_error_count

-   provided in file:
    [snmplib/parse.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/parse.c?view=markup)

## parse_get_token

-   provided in file:
    [snmplib/parse.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/parse.c?view=markup)

## read_config_register_app_prenetsnmp_mib_handler

-   provided in file:
    [snmplib/read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/read_config.c?view=markup)

## read_config_register_const_config_handler

-   provided in file:
    [snmplib/read_config.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/read_config.c?view=markup)

## register_read_only_int_instance

-   provided in file:
    [agent/helpers/instance.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/helpers/instance.c?view=markup)

## release_index

-   provided in file:
    [agent/agent_index.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_index.c?view=markup)

## scapi_get_proper_priv_length

-   provided in file:
    [snmplib/scapi.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/scapi.c?view=markup)

## sched_nextrowtime

-   provided in file:
    [agent/mibgroup/disman/schedule/schedCore.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/disman/schedule/schedCore.c?view=markup)

## send_trap_pdu

-   provided in file:
    [agent/agent_trap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_trap.c?view=markup)

## send_v3trap

-   provided in file:
    [agent/agent_trap.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_trap.c?view=markup)

## set_all_requests_error

-   provided in file:
    [agent/snmp_agent.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/snmp_agent.c?view=markup)

## snmp_open_ex

-   provided in file:
    [snmplib/snmp_api.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_api.c?view=markup)

## swrun_max_processes

-   provided in file:
    [agent/mibgroup/host/data_access/swinst.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swinst.c?view=markup),
    [agent/mibgroup/host/data_access/swrun.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/mibgroup/host/data_access/swrun.c?view=markup)

## tdomain_unregister

-   provided in file:
    [snmplib/snmp_transport.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_transport.c?view=markup)

## text_token_container_from_file

-   provided in file:
    [snmplib/text_utils.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/text_utils.c?view=markup)

## timeval_tticks

-   provided in file:
    [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)

## u64copy

-   provided in file:
    [snmplib/int64.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/int64.c?view=markup)

## uatime_ready

-   provided in file:
    [snmplib/tools.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/tools.c?view=markup)

## unregister_indexes

-   provided in file:
    [agent/agent_index.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/agent/agent_index.c?view=markup)

## unregister_sec_mod

-   provided in file:
    [snmplib/snmp_secmod.c](http://net-snmp.svn.sourceforge.net/viewvc/net-snmp/trunk/net-snmp/snmplib/snmp_secmod.c?view=markup)