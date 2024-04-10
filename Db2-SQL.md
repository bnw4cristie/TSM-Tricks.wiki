just a collection of SQL commands

# Container
## Container fragmentation
> **PREFACE:** most select querys do not concider or identify containers that are new or just created for storing data. Therefore all examples below include a where clause `days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10` skipping all containers accessed within the last 10 days. Please adapt this value to your request.

- get containers, that are filled less than X % and have been last accessed more than Y days

   `select count(*) as "# number" from CONTAINERS  where ( (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.X and days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>Y and STATE='AVAILABLE')`

   e.g. for less than 5% and 10 days:

      select count(*) as "# number" from CONTAINERS
        where (
          (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95
        and
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )

   .. same, but limit to _DEDUP_ CONTAINERS only 

      select count(*) as "# number", TYPE from CONTAINERS
        where (
          (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95
        and
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )
        group by TYPE

- estimate potential of space savings for container with at least 95% free space

      select (sum(TOTAL_SPACE_MB)-sum(FREE_SPACE_MB)) as "savings (MB)"from CONTAINERS
        where (
          (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95
        and
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )

- show 10 container with the best space savings ratio, consider just those last written more than 10 days

      select container_name, (FREE_SPACE_MB / TOTAL_SPACE_MB) as FREE_SPACE_RATIO, FREE_SPACE_MB from CONTAINERS
        where
        (
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )
        order by FREE_SPACE_RATIO DESC limit 10
  - as before, but for _DEDUP_ containers only
  
        select container_name, (FREE_SPACE_MB / TOTAL_SPACE_MB) as FREE_SPACE_RATIO, FREE_SPACE_MB from CONTAINERS
          where
          (
            days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
          and
            STATE='AVAILABLE'
          and
            TYPE='DEDUP'
          )
          order by FREE_SPACE_RATIO DESC limit 10


- create commands for moving fragmented containers

      select 'move container ' ||
        container_name || ' wait=yes' as "TSM"
      from containers 
      where (
        (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95 
      and
        days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10 
      and
        STATE='AVAILABLE'
      )
      limit 5

  - replace `as "TSM"` with `as "<your instance name>"` and you can issue the commands using _command routing_ or in _macro files_, e.g.

        Protect: TSMPROD>select 'move container ' ||  container_name || ' wait=yes' as "TSMPROD" from containers where (  (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95 and  days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10 and  STATE='AVAILABLE') limit 5
        
        TSMPROD: move container G:\TSMContainer4\08\000000000000089c.ncf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d1e.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d21.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d43.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d4d.dcf wait=yes