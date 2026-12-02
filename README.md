<h1 align="center">VM_Not Aware</h1>
<p align="center"> The guide to bypass VM-detection for VMware </p>

---

## Requirements

* VMware Workstation
* A Windows 10 installation ISO
* [VmwareHardenedLoader](https://github.com/hzqst/VmwareHardenedLoader) for additional hardening  

---

## Instructions

### Before Installation

1. **New VM Creation**   
   Create a new virtual machine in VMware Workstation. Select **Windows 10** as the guest OS.

2. **Hardware Specifications**   
   * **Disk Size:** Use more than 80 GB (128 GB recommended)
   * **RAM:** More than 4 GB (8 GB recommended)
   * **CPU Cores:** 4 cores or more

3. **Initial Setup**   
   Before finishing the VM creation wizard, uncheck **Power on this virtual machine after creation**.  
   Once done, click **Finish**.

4. **Adjusting Virtual Disks**   
   Go to **Edit virtual machine settings**:   
   * Copy the Hard Disk `Disk File` path.
   * Remove the existing Hard Disk and re-add it as a **SCSI** disk, using the previously copied path as an existing virtual disk.

5. **Switch Firmware from EFI to BIOS**   
   Go to **Edit virtual machine settings**:
   * **Options** -> **Advanced** and select **BIOS** under **Firmware type**.

6. **Replace Firmware Files**   
   Replace your VM’s current firmware files with those found in the `Patched` folder provided in this repository.
   Firmware-Folder VMware located at:
   * **Windows:** `C:\Program Files (x86)\VMware\VMware Workstation\x64`
   * **Linux:** `/usr/lib/vmware/roms`

7. **Editing .VMX file**   
   Edit the `.vmx` file and append the following lines at the bottom (check for duplicate parameters and replace existing ones):
   ```ini
   board-id.reflectHost = "TRUE"
   hw.model.reflectHost = "TRUE"
   serialNumber.reflectHost = "TRUE"
   smbios.reflectHost = "TRUE"
   smbios.noOEMStrings = "TRUE"
   acpi.passthru.bios = "TRUE"
   acpi.passthru.cpu = "TRUE"
   chipset.useAcpiBattery = "FALSE"
   chipset.useApmBattery = "FALSE"
   uuid.bios = "aa 11 bb 22 cc 33 dd 44-ee 55 ff 66 aa 77 bb 88"

   pciBridge0.present = "FALSE"
   serial0.autodetect = "FALSE"
   floppy0.present = "FALSE"
   floppy1.present = "FALSE"
   serial1.present = "FALSE"
   parallel0.present = "FALSE"
   parallel1.present = "FALSE"
   pciBridge5.present = "FALSE"
   pciBridge6.present = "FALSE"
   pciBridge7.present = "FALSE"
   ide0.present = "FALSE"
   vmci0.present = "FALSE"
   sata0.present = "FALSE"
   usb_xhci.present = "FALSE"
   vmmouse.present = "FALSE"
   usb_xhci:4.present = "FALSE"

   vhv.enable = "FALSE"
   hypervisor.cpuid.v0 = "FALSE"
   CPUID.1.ECX = "-------------------------------0"
   cpuid.40000000.eax = "00000000000000000000000000000000"
   cpuid.40000000.ebx = "00000000000000000000000000000000"
   cpuid.40000000.ecx = "00000000000000000000000000000000"
   cpuid.40000000.edx = "00000000000000000000000000000000"
   monitor_control.virtual_rdtsc = "FALSE"
   monitor_control.disable_directexec = "TRUE"
   monitor_control.disable_chksimd = "TRUE"
   monitor_control.disable_ntreloc = "TRUE"
   monitor_control.disable_selfmod = "TRUE"
   monitor_control.disable_reloc = "TRUE"
   monitor_control.disable_btinout = "TRUE"
   monitor_control.disable_btmemspace = "TRUE"
   monitor_control.disable_btpriv = "TRUE"
   monitor_control.disable_btseg = "TRUE"

   mce.enable = "TRUE"
   mks.enable3d = "FALSE"
   svga.autodetect = "FALSE"
   svga.graphicsMemoryKB = "4194304"
   tools.syncTime = "FALSE"
   tools.remindInstall = "TRUE"
   tools.upgrade.policy = "manual"
   time.synchronize.continue = "FALSE"
   time.synchronize.restore = "FALSE"
   time.synchronize.resume.disk = "FALSE"
   time.synchronize.shrink = "FALSE"
   time.synchronize.tools.startup = "FALSE"
   time.synchronize.tools.enable = "FALSE"
   isolation.tools.getPtrLocation.disable = "TRUE"
   isolation.tools.setPtrLocation.disable = "TRUE"
   isolation.tools.setVersion.disable = "TRUE"
   isolation.tools.getVersion.disable = "TRUE"
   isolation.tools.dnd.disable = "TRUE"
   isolation.tools.copy.disable = "TRUE"
   isolation.tools.paste.disable = "TRUE"
   isolation.tools.setGUIOptions.enable = "FALSE"
   isolation.tools.hgfs.disable = "TRUE"
   isolation.tools.autoInstall.disable = "TRUE"
   monitor_control.restrict_backdoor = "TRUE"
   logging = "FALSE"

   disk.enableUUID = "TRUE"
   scsi0:0.productID = "ST250DM001"
   scsi0:0.vendorID = "Seagate"
   scsi0:0.revision = "0001"

   ethernet0.virtualDev = "e1000e"
   ethernet0.ignoreDeviceGuid = "TRUE"
   ethernet0.addressType = "static"
   ethernet0.address = "00:16:02:A6:87:3B"
   ethernet0.checkMACAddress = "false"

   mem.hotadd = "FALSE"
   sched.mem.pshare.enable = "FALSE"
   mainMem.useNamedFile = "FALSE"
   sched.mem.maxmemctl = "0"
   MemTrimRate = "0"
   ```

8. **Patch VMware serial number prefix**   
* For Linux:
  ```bash
  sudo cp /usr/lib/vmware/bin/vmware-vmx /usr/lib/vmware/bin/vmware-vmx.bak && sudo /usr/bin/perl -pi -e 's/VMware-%s/Asus  -%s/g' /usr/lib/vmware/bin/vmware-vmx
* For Windows:
  * Download and install [HxD](https://mh-nexus.de/en/hxd/) 
  * Open **vmware-vmx.exe** from `C:\Program Files (x86)\VMware\VMware Workstation\x64` (back up vmware-vmx.exe first)
  * Press `Ctrl + R`, set search to `VMware-%s` and replace with `Asus  -%s` (keep exact length)
  * Save the file with Ctrl + S

### Setup & VMX Configuration   
9. **After Windows Installation**   
   Once Windows is installed, remove the CD/DVD drive entirely from the VM settings. Do **not** install VMware Tools.

10. **Hardened Loader Setup**   
   Download and extract [VmwareHardenedLoader](https://github.com/hzqst/VmwareHardenedLoader).  
   Run the `install.bat` from the `bin` folder as Administrator.  
   After the script completes, reboot and then shut down the VM.
---

## Credits:  
[VmwareHardenedLoader](https://github.com/hzqst/VmwareHardenedLoader) by hzqst - A powerful tool for hardening VMware virtual machines against detection

