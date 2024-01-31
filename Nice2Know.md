# Nice2Know

## Occupancy
- Meaning of different measures in the `occupancy` table
  - `LOGICAL_MB` is the amount of space that is used by a file space **after it is reduced by data deduplication**.
  - `REPORTING_MB` is the amount of space that is occupied **before the data is deduplicated**.
  - `PHYSICAL_MB` represents the amount of space that is used by physical files, **including empty space within aggregates**.
    - In an *aggregate* TSM collects small files from a single node as well for efficient network transfer as for optimized storage usage and later on storage operations such as migrating, moving, backing up.
  - e.g.
<code>
Protect: TSM>select NODE_NAME, -
         sum(PHYSICAL_MB)  as "PHYSICAL MB", -
         sum(LOGICAL_MB)   as "LOGICAL MB",  -
         sum(REPORTING_MB) as "REPORTING MB" -
         from OCCUPANCY group by NODE_NAME

NODE_NAME                        PHYSICAL MB                         LOGICAL MB                          REPORTING MB
----------------------------     -------------------------------     -------------------------------     -------------------------------
2016-TBMR                        108509.24                           108509.24                           108518.20
BNW-LB                           9.96                                9.96                                9.96
BNW-TBMR-L                       5811.37                             5736.41                             5736.41
CENT65-TBMR                      3382.39                             3382.39                             3382.39
GT56                             0.05                                0.05                                17070.61
GT57                                                                                                     7134.08
WTX                                                                                                      13142.77</code>