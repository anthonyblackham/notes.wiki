### Installation

- Get both distros on their own bootable media.
- Unplug all drives except the one you want to install windows on
- Install Windows

### Windows Configs

- Install Firefox + Ublock Origin
- Install AMD Driver
- Install Windows Update Assistant to get latest Windows

### Debloating

these steps assume running 2020H2 or later.

Kill Cortana:

run powershell as an administrator

```
Get-AppxPackage -allusers Microsoft.549981C3F5F10 | Remove-AppxPackage
```

Kill Bing:

regedit

```
Computer\HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Windows\Explorer
```

To create the new key, right-click the Explorer folder and select `New | DWORD (32-bit) Value`. Give the new key the name `DisableSearchBoxSuggestions`

Now, double-click the DisableSearchBoxSuggestions key you just created and change the Value data box to 1.

Exit out of the Registry File Editor. You will have to restart your Windows 10 PC

### Installing Linux

Plug harddrive back in.
Put in bootable media, install alongside windows.
may need to update grub with `sudo update-grub`

### Linux Configurations:

Install ReFind

```
$ sudo apt-add-repository ppa:rodsmith/refind
$ sudo apt-get update
$ sudo apt-get install refind
```

To install the minimal theme create a themes folder in the rEFInd boot directory at `/boot/efi/EFI/refind`

clone the repository using this command:

```
git clone https://github.com/EvanPurkhiser/rEFInd-minimal.git
```

add `include themes/rEFInd-minimal/theme.conf` at the end of `refind.conf`


### Pop OS Configs

Installing Refind:

```
sudo apt-get install refind
```

Using LUKS encrypted system

create file called `refind.linux.conf` in your boot partition (check uuid with `sudo blkid`)

```
"Boot with standard options"  "root=UUID=80c1b568-6346-4a3d-9916-d0000b085cca cryptdevice=/dev/sda2:cryptroot:allow-discards ro rootfstype=ext4 quiet splash vt.handoff=7"

or 

"Boot with standard options"  "root=UUID=220e8e2d-60a5-49a7-b5e0-80afde256ed6 cryptdevice=/dev/sda3:cryptroot:allow-discards ro rootfstype=ext4 quiet splash vt.handoff=7"
```
 
