Welcome to Bjørn's TSM-Tricks wiki :-)

Here I'll collect all the stuff and information I call useful but sometimes hard to find (again) dealing with IBM Storage Protect formerly known as *Tivoli Storage Manager (TSM)*

well, you'll figure out, I'm Linux addicted, so please forgive my ignorance of Windows.

<img src="https://www.pngall.com/wp-content/uploads/2018/04/Under-Construction-PNG.png" alt="This page is under construction!" width="100"/>
This page is (always) under construction ;-)
<img src="https://www.pngall.com/wp-content/uploads/2018/04/Under-Construction-PNG.png" alt="This page is under construction!" width="100"/>


**Just becoming familiar with this GitHub flavor of wiki, I apologize for moving and reorganizing the content frequently.**
***


# Background Information

# Tipps 'n' Tricks
- [Manpage of `dsmadmc`](https://github.com/bnw4cristie/TSM-Tricks/wiki/manpage-dsmadmc)
- [Starting Servers in Maintenance Mode](https://github.com/bnw4cristie/TSM-Tricks/wiki/TSM-Maintenance-Mode)
- [Use of `screen` (Linux + AIX only)](https://github.com/bnw4cristie/TSM-Tricks/wiki/screen)

- [Recipe for moving a TSM instance to another host (Linux only)](https://github.com/bnw4cristie/TSM-Tricks/blob/main/Recipes/Moving_a_TSM_instance_to_another_host.md)
- [Recipe for offline Reorganization of a DB2 in the scope of TSM/ISP](https://github.com/bnw4cristie/TSM-Tricks/tree/main/DB2)
- [Signing Linux Kernel Modules (t.b.d.)]
# Workarounds
- [Running the TSM scheduler as a systemd service](https://github.com/bnw4cristie/TSM-Tricks/wiki/TSM-Scheduler-as-systemd-service)

# Nice2Know (N2K)
- [initial, actually unsorted](https://github.com/bnw4cristie/TSM-Tricks/wiki/Nice2Know)

# useful links
## Download Links
- IBM FTP Server containing all "free" Software
  - [BA-Client Releases](https://public.dhe.ibm.com/storage/tivoli-storage-management/maintenance/client/)
  - [BA-Client Fixpacks](https://public.dhe.ibm.com/storage/tivoli-storage-management/patches/client/)
  - [Server Fixpacks](https://public.dhe.ibm.com/storage/tivoli-storage-management/patches/server/)
  - [ISP Operations Center Releases](https://public.dhe.ibm.com/storage/tivoli-storage-management/maintenance/opcenter/)
  - [ISP Operations Center Fixpacks](https://public.dhe.ibm.com/storage/tivoli-storage-management/patches/opcenter/) <br>
  **IMPORTANT: IBM stopped the delivery of Fixpacks with version 8.1.16! Since then only e-fixes can requested from the support!**
## IBM documentation
- [ISP New Features and updates overview](https://www.ibm.com/docs/en/storage-protect/8.1.21?topic=servers-whats-new)
- [List of APARs fixed](https://www.ibm.com/support/pages/node/6447173)
- [ISP 8.1.21 Admin Command Reference](https://www.ibm.com/docs/en/storage-protect/8.1.21?topic=utilities-administrative-commands)
- [ISP 8.1.21 Server Options Reference](https://www.ibm.com/docs/en/storage-protect/8.1.21?topic=utilities-server-options)
- [ISP 8.1.21 Client Options Reference](https://www.ibm.com/docs/en/storage-protect/8.1.21?topic=options-client-reference)
### further IBM documentation
- [IBM Spectrum Protect Blueprints, including tools for sizing and performance measurement](https://www.ibm.com/support/pages/node/1146352)
  - [IBM Disk Performance Monitoring Tool]
- [(Background-)Information about Distributing ISP Certificates to the clients](https://www.ibm.com/docs/en/storage-protect/8.1.21?topic=errors-automating-distribution-storage-protect-server-certificate-clients)
- [IBM Spectrum Protect server-supported file systems](https://www.ibm.com/support/pages/ibm-spectrum-protect-server-supported-file-systems)
### other Ressouces
- [Landing Page for Support suggested by Holger Martens/IBM including overview on latest versions ](https://www.ibm.com/support/pages/node/1088176)