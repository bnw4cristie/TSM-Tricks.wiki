IBM offers a _diskperf tool_ for measuring the performance of the attached disk in the scope of database and storagepool usage.

The script cannot be found directly using google or so, because it's part of the [IBM Storage Protect Blueprints Toolset](https://www.ibm.com/support/pages/ibm-storage-protect-blueprints). The download link are at the bottom of the page, just scroll down.

An [IBM Technote on the diskperf tool](https://www-01.ibm.com/support/docview.wss?uid=swg22015809) gives some hints in interpreting the results, but does not include a link for the download (the link towards the blueprints itself is also broken).

With Blueprint Version 5.1 IBM changed the name of the diskperf tool to _spdiskperf.pl_ and put all tools (also for all supported operating system) in one single [zip file](https://www.ibm.com/support/pages/system/files/inline-files/sp-config-v51.zip).<br>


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