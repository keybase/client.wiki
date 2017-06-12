## Unable to load KBFS (Fuse kext can't load)

### Explanation

FUSE needs to register a virtual device for exchanging messages between the kernel and the actual file system implementation running in user space. The number of available device slots is limited by MacOS. If you are using other software like VMware, VirtualBox, TunTap, Intel HAXM, that use up all free device slots, FUSE will not be able to register its virtual device.

On a brand new install of macOS 10.12 there are six free device slots. VMware and VirtualBox require multiple slots each. TunTap (VPN) requires two slots. Intel HAXM requires at least one slot.

(https://github.com/osxfuse/osxfuse/issues/358#issuecomment-279086264)

### Solutions

- Unload smb kext (if not connecting to Windows machines): `sudo kextunload -b com.apple.filesystems.smbfs`
- Quit VMWare
- Uninstall VirtualBox, and reboot (VirtualBox takes up slots even if it's not running)
- Unload Intel HAXM: `sudo kextunload -b com.intel.kext.intelhaxm`
- Fix driver permissions: `sudo touch /System/Library/Extensions`

### Related error messages
- `KextManager failed to load with status: -603946985`


