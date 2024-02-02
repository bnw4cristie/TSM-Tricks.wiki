# N2K: DB2 Occupancy vs. Auditocc Table
![](https://camo.githubusercontent.com/82019ed57614a9e6f6e24c89c27420949c5a562d11bc4429ecfabe6ac1867d57/68747470733a2f2f7777772e706e67616c6c2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031382f30342f556e6465722d436f6e737472756374696f6e2d504e472e706e67)
## Meaning of different measures in the `OCCUPANCY` table
- `LOGICAL_MB` is the amount of space that is used by a file space **after it is reduced by data deduplication**.
- `REPORTING_MB` is the amount of space that is occupied **before the data is deduplicated**.
- `PHYSICAL_MB` represents the amount of space that is used by physical files, **including empty space within aggregates**.
  - In an *aggregate* TSM collects small files from a single node as well for efficient network transfer as for optimized storage usage and later on storage operations such as migrating, moving, backing up.

## Meaning of the entries in the `AUDITOCC` table
| Entry | Meaning |
| :----:| :------ |
| `BACKUP_MB` | |
| `BACKUP_COPY_MB` | |
| `ARCHIVE_MB` | |
| `ARCHIVE_COPY_MB` | |
| `SPACEMG_MB` | |
| `SPACEMG_COPY_MB` | |
| `TOTAL_MB` | |
| `BACKUP_ACTIVE_MB` | |

## Important Remarks
Depending on the kind of the storagepool some measures are not accessable:
- for `Directory Container Pools`, there will be no values for `LOGICAL_MB` and `PHYSICAL_MB`
- for *Tape*- and #`FILE` Devclasses the value for `PHYSICAL_MB` will be larger due to the *space within aggregates*, this gap can raise up to 50% (observed by the author)


## Example Values 
### for `OCCUPANCY` table

    Protect: TSM>select NODE_NAME, -
             sum(PHYSICAL_MB)  as "PHYSICAL MB", -
             sum(LOGICAL_MB)   as "LOGICAL MB",  -
             sum(REPORTING_MB) as "REPORTING MB" -
             from OCCUPANCY group by NODE_NAME
    
    NODE_NAME                             PHYSICAL MB                 LOGICAL MB               REPORTING MB
    ----------------------     ----------------------     ----------------------     ----------------------     
    2016-TBMR                               108509.24                  108509.24                  108518.20
    CENT65-TBMR                               3382.39                    3382.39                    3382.39
    GT56                                         0.05                       0.05                   17070.61
    GT57                                                                                            7134.08
    LB                                           9.96                       9.96                       9.96
    TBMR-L                                    5811.37                    5736.41                    5736.41
    WTX                                                                                            13142.77

### and the same nodes in the `AUDITOCC` table

    Protect: TSM>select NODE_NAME, TOTAL_MB from auditocc          
    
    NODE_NAME                                TOTAL_MB
    ----------------------     ----------------------
    2016-TBMR                                  108518
    CENT65-TBMR                                  3382
    GT56                                        17071
    GT57                                         7134
    LB                                             10
    TBMR-L                                       5736
    WTX                                         13143
