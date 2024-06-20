## Check Numbering - Category

| Range     | Category      | Description
|:----      |:---           | ---
| 0xxx      | OS            | distribution, kernel, glibc, ulimit ...
| 1xxx      | CPU           | governor, EBP, c-states, powersavings ...
| 2xxx      | MEMORY        | THP, NUMA, vm.* ...
| 3xxx      | NETWORK       | tcp, kernel parameter, adapter ...
| 4xxx      | FILESYSTEM    | xfs, gpfs ...
| 5xxx      | DISK/SAN      | io scheduler, scsi adapter
| 6xxx      | ???           | 
| 7xxx      | HA            | pacemaker, corosync
| 8xxx      | HANA          | 
| 9xxx      | MONITORING    | agents  


## Check Header

- check for virtualization
- check for Intel/IBM Power
- check for SLES/RHEL
- check for Hyperscaler - Azure, Amazon, Google, IBM, ...