# Nice2Know

## Occupancy
- Meaning of different measures in the `occupancy` table
  - `LOGICAL_MB` is the amount of space that is used by a file space **after it is reduced by data deduplication**.
  - `REPORTING_MB` is the amount of space that is occupied **before the data is deduplicated**.
  - `PHYSICAL_MB` represents the amount of space that is used by physical files, **including empty space within aggregates**.
