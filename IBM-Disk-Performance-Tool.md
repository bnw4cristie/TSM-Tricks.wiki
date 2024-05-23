IBM offers a _diskperf tool_ for measuring the performance of the attached disk in the scope of database and storagepool usage.

The script cannot be found directly using google or so, because it's part of the [IBM Storage Protect Blueprints Toolset](https://www.ibm.com/support/pages/ibm-storage-protect-blueprints). The download link are at the bottom of the page, just scroll down.

An [IBM Technote on the diskperf tool](https://www-01.ibm.com/support/docview.wss?uid=swg22015809) gives some hints in interpreting the results, but does not include a link for the download (the link towards the blueprints itself is also broken).

With Blueprint Version 5.1 IBM did something really silly:
- First, IBM sets up a file tree for differing Windows from Linux and AIX.
- Within the [`.zip` file](https://www.ibm.com/support/pages/system/files/inline-files/sp-config-v51.zip) there's as well a script called `spdiskperf.pl` as one named `tsmdiskperf.pl`. Comparing both, you'll figure out only that lines differ, where the script name is mentioned.
- Within the [`.tar.gz` file](https://www.ibm.com/support/pages/system/files/inline-files/sp-config.tar.gz), there's still `tsmdiskperf.pl` only :confused:
- comparing the `tsmdiskperf.pl` in version 5.1 with version 4.4 (while the file is still called [`tsmconfig_v43`](https://www.ibm.com/support/pages/system/files/inline-files/tsmconfig_v43_0.zip)), the changes are -- cosmetic only:
  - IBM _Storage_ Protect instead of IBM _Spectrum_ Protect
  - using the folder structure mentioned above to access the dependent binaries
  - **BUT**, the binaries for Linux (`ldeedee`) and AIX (`adeedee`) are binary identical, only the windows tool differs


## General Remarks
- using Linux some additional packages are needed:
  - Debian / Ubuntu:<br>`sudo apt-get install sysstat`
  - SLES (at least SLES12):<br>`sudo zypper install sysstat iotop`
  - RHEL + Derivates:<br>`dnf -y install sysstat cpan`
- upcoming with version 5.1 especially the linux tools have no _execution bit_ set, so you have set it before using the diskperf tool:<br>
  `sudo chmod +x SP-Config/sp-config/bin/linux/*`

## Usage
The tsmdiskperf^H _spdiskperf_-Tool supports different workloads such as *db* or *stgpool* and also different access modes, number of parallel threads and so on:<br>
```
USAGE: perl spdiskperf.pl workload=db|stgpool \
                           [fslist=/fs1,/fs2,...] \
                           [mode=readonly|writeonly|writeread|writerandread|randreadonly] \
                           [readers=num] \
                           [devs=dev1,dev2,...] \
                           [rand=randlow|randmed|randhigh] \
                           [size=xsmall]
```
with
  - `workload=db|stgpool` : switch between typical access pattern for db or stgpool
  - `[fslist=/fs1,/fs2,...]` : list of filesystems, given by it's path. Optional, default setting is `/tsminst1/TSMfile00` / `/tsminst1/TSMdbspace00`
  - `[mode=readonly|writeonly|writeread|writerandread|randreadonly]`
  - `[readers=num]` : , default is `-1` which means th..
  - `[devs=dev1,dev2,...]` : list of filesystems given by it' device path. *Optional*, default is usage of `fslist=`
  - `[rand=randlow|randmed|randhigh]` : t.b.d.
  - `[size=xsmall]` : setting for small environment limits the number of I/Os per Thread to 5000 (instead of 250k for <= 4 Filespaces, 500k for <= 8 Filespaces)

## Experience & Pain Points
- Using the `devs=` option expects a database directory for _tsminst1_:<br>
  `ERROR: The directory /tsminst1/TSMdbspace00 does not exist`<br>
  => using this option with a setup not fulfilling the blueprint completely, does not work :-(
  => use the (default) `fslist=` option instead

### Silly, non-reliable or missing values
- Running both tools (`tsmdiskperf.pl` V4.3 as well as `spdiskperf.pl` V5.1) either on _Debian 12_ or _RockyLinux 9.4_ fails on calculating the _Throughput_ values:<br>
  Example from a _Rocky Linux 9.4_ host, testing an single nvme disk:<br>
  ```
  $ sudo perl -f SP-Config/sp-config/spdiskperf.pl workload=db mode=writeread fslist=/mnt/nvme/
  ======================================================================
  : IBM Storage Protect disk performance test	(Program version 5.1)
  :
  : Workload type:		db
  : Number of filesystems:	1
  : Mode:				writeread
  : Thread count per FS:		2
  : I/Os per thread:		250000
  : File size:			10 GB
  :
  ======================================================================
  :
  : Creating files of 10 GB to simulate IBM Storage Protect DB.
  : Issuing command SP-Config/sp-config/bin/linux/ldeedee if=/dev/randmed of=/mnt/nvme/disk_perf__1 bs=1024k count=10240 dio=2 > /dev/null 2>&1
  : Issuing command SP-Config/sp-config/bin/linux/ldeedee if=/dev/randmed of=/mnt/nvme/disk_perf__2 bs=1024k count=10240 dio=2 > /dev/null 2>&1
  :
  : Beginning I/O test.
  : The test can take upwards of ten minutes, please be patient ...
  : All threads are finished.  Stopping iostat process with id 12869
  ===================================================================
  RESULTS:
  :  Devices reported on from  output:
  :  dm-2 
  :
  :  Average R Throughput (KB/sec):	0.00
  :  Average W Throughput (KB/sec):	0.00
  :  Avg Combined Throughput (MB/sec):	0.00
  :  Max Combined Throughput (MB/sec):	0.00
  :
  :  Average IOPS:			39201.91
  :  Peak IOPS:				63726.42 at 05/23/2024 09:37:47
  :
  :  Total elapsed time (seconds):	52
  ```
- Testing a `M.2-Sata` disk in comparison, the IOPS values do not look very reliable, as they are around **8 times higher** than those of the technically more powerful disk:<br>
  _Testing my Notebook having a single M.2-SATA ssd only:_<br>
  ```
  $ sudo perl -f tsmconfig/tsmdiskperf.pl workload=db fslist=/local/
  ======================================================================
  : IBM Spectrum Protect disk performance test	(Program version 4.3)
  :
  : Workload type:		db
  : Number of filesystems:	1
  : Mode:				writeread  
  : Thread count per FS:		2
  : I/Os per thread:		250000
  : File size:			10 GB
  :
  ======================================================================
  [ ... ]
  ===================================================================
  :  RESULTS:
  [ ... ]
  :  Average IOPS:			315366.57
  :  Peak IOPS:				315366.57 at  
  :
  :  Total elapsed time (seconds):	98
  ```
- Using the same disk, but with a different workload, the values are even higher:<br>
  ```
  $ sudo perl -f tsmconfig/tsmdiskperf.pl workload=stgpool mode=writeread fslist=/local/
  ======================================================================
  : IBM Spectrum Protect disk performance test	(Program version 4.3)
  :
  : Workload type:		stgpool
  : Number of filesystems:	1
  : Mode:				writeread
  : Files to write per fs:	5
  : File size:			2 GB
  : Workload type:		db
  :
  ======================================================================
  [ ... ]
  ===================================================================
  :  RESULTS:
  [ ... ]
  :
- Testing a `M.2-Sata` disk in comparison, the IOPS values do not look very reliable, as they are around **8 times higher** than those of the technically more powerful disk:<br>
  _Testing my Notebook having a single M.2-SATA ssd only:_<br>
  ```
  $ sudo perl -f tsmconfig/tsmdiskperf.pl workload=db fslist=/local/
  ======================================================================
  : IBM Spectrum Protect disk performance test	(Program version 4.3)
  :
  : Workload type:		db
  : Number of filesystems:	1
  : Mode:				writeread  
  : Thread count per FS:		2
  : I/Os per thread:		250000
  : File size:			10 GB
  :
  ======================================================================
  [ ... ]
  ===================================================================
  :  RESULTS:
  [ ... ]
:  Average IOPS:			1168376.06
:  Peak IOPS:				1168376.06 at  
:
:  Total elapsed time (seconds):	267

  ```
$ sudo perl -f SP-Config/sp-config/spdiskperf.pl workload=stgpool mode=writeonly fslist=/mnt/nvme
[sudo] password for bnw: 
======================================================================
: IBM Storage Protect disk performance test	(Program version 5.1)
:
: Workload type:		stgpool
: Number of filesystems:	1
: Mode:				writeonly
: Files to write per fs:	5
: File size:			2 GB
:
======================================================================
:
: Beginning I/O test.
: The test can take upwards of ten minutes, please be patient ...
: Starting write thread ID: 1 on filesystem /mnt/nvme
: All threads are finished.  Stopping iostat process with id 26102
===================================================================
:  RESULTS:
:  Devices reported on from  output:
:  dm-2
:
:  Average R Throughput (KB/sec):	0.00
:  Average W Throughput (KB/sec):	0.00
:  Avg Combined Throughput (MB/sec):	0.00
:  Max Combined Throughput (MB/sec):	0.00
:
:  Average IOPS:			3.50
:  Peak IOPS:				69.90 at 05/23/2024 04:24:51
:
:  Total elapsed time (seconds):	133
===================================================================


