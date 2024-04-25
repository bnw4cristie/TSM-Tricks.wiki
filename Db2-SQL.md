just a collection of SQL commands

# Container
## Container fragmentation
> **PREFACE:** most select querys do not concider or identify containers that are new or just created for storing data. Therefore all examples below include a where clause `days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10` skipping all containers accessed within the last 10 days. Please adapt this value to your request.

- get containers, that are filled less than 5 % and have been last accessed more than 10 days

      select STGPOOL_NAME, TYPE, count(*) as "# number" from CONTAINERS
        where (
          (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95
        and
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )
        group by STGPOOL_NAME, TYPE

- estimate potential of space savings for container with at least 95% free space

      select STGPOOL_NAME, TYPE, (sum(TOTAL_SPACE_MB)-sum(FREE_SPACE_MB)) as "savings (MB)"from CONTAINERS
        where (
          (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95
        and
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )
        group by STGPOOL_NAME, TYPE

- show 10 container with the best space savings ratio, consider just those last written more than 10 days

      select container_name, (FREE_SPACE_MB / TOTAL_SPACE_MB) as FREE_SPACE_RATIO, FREE_SPACE_MB from CONTAINERS
        where (
          days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
        and
          STATE='AVAILABLE'
        )
        order by FREE_SPACE_RATIO DESC limit 10
  - as before, but for _DEDUP_ containers only
  
        select container_name, (FREE_SPACE_MB / TOTAL_SPACE_MB) as FREE_SPACE_RATIO, FREE_SPACE_MB from CONTAINERS
          where (
            days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10
          and
            STATE='AVAILABLE'
          and
            TYPE='DEDUP'
          )
          order by FREE_SPACE_RATIO DESC limit 10


- create commands for moving fragmented containers order by most highest free space ration first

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
      order by (FREE_SPACE_MB / TOTAL_SPACE_MB) DESC limit 5

  - replace `as "TSM"` with `as "<your instance name>"` and you can issue the commands using _command routing_ or in _macro files_, e.g.

        Protect: TSMPROD>select 'move container ' ||  container_name || ' wait=yes' as "TSMPROD" from containers where (  (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95 and  days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10 and  STATE='AVAILABLE') order by (FREE_SPACE_MB / TOTAL_SPACE_MB) DESC limit 5
        
        TSMPROD: move container G:\TSMContainer4\08\000000000000089c.ncf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d1e.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d21.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d43.dcf wait=yes
        
        TSMPROD: move container G:\TSM_VECONTAINER1\CF1\0d\0000000000000d4d.dcf wait=yes

> EXCURSE: put the select request in a script to create a macro file located at `c:\tmp\movecontainer.mac`

    DEFine SCRipt Automove-container DESCription="[AUTO] A script creating a macro for manual container move due to their fragmentation"
    UPDate SCRipt Automove-container "/* get eligible container and write MOVE commands to macro file */" line=5
    UPDate SCRipt Automove-container "select 'move container ' ||  container_name || ' wait=yes' as 'TSM' from containers where (  (FREE_SPACE_MB / TOTAL_SPACE_MB)>0.95 and  days(CURRENT_TIMESTAMP)-days(LASTWR_DATE)>10 and  STATE='AVAILABLE') limit 5>'C:\tmp\movecontainer.mac'" line=10
    UPDate SCRipt Automove-container "/* run macro file */" line=15
    UPDate SCRipt Automove-container "MACRO 'C:\tmp\movecontainer.mac'" line=20