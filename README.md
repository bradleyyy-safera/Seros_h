# Seros_h
this is my great operating system 
# real hardware 
Booting the Safera Kernel on Real Hardware (Read This First)

Status: This release has been successfully tested on QEMU (Legacy BIOS mode) and on real hardware (a desktop PC with an Intel CPU, CSM enabled). Boot, the SaferaFS2 filesystem, and core applications have all been verified working. The release is stable for initial use, but it is still new — always try it in QEMU first before using it on a production machine.

Requirements

· Legacy BIOS boot (CSM / "Legacy" / "Compatibility Support Module"). Pure UEFI machines (CSM unavailable) cannot boot it. Turn Secure Boot off.
· At least 8 MB of RAM (32 MB or more recommended for the browser and graphics apps).
· VGA — any normal PC/laptop in legacy mode.
· PS/2 keyboard or USB keyboard with "USB Legacy Support" enabled in the BIOS.
· ATA/IDE disk for saving files (optional but recommended). Set SATA mode to IDE/Compatibility, not AHCI.
· Network (optional) — only needed for internet browsing through the built-in browser. Internal pages (seros://) work without a network.

Write to a USB stick (everything on the stick is erased!)

· Linux/macOS: sudo dd if=earos-os-1.0.img of=/dev/sdX bs=1M conv=fsync (replace sdX with your stick — double-check it!)
· Windows: Rufus → select the .img → "DD Image mode"; or balenaEtcher. The .iso is also hybrid and can be written the same way.
· CD/DVD: burn earos-os-1.0.iso.
  Then boot from the USB/CD (boot menu key: F12 / F9 / Esc / F8 ...).

Boot menu

At the first screen: "press 6 for 64-bit mode (default: 32-bit in 3 s)".

· 32-bit mode works on every x86 CPU (including 64-bit ones). This is the mode verified on real hardware.
· 64-bit mode requires a 64-bit CPU and is newer / less tested.

Saving files (SaferaFS2)

Files are saved on an ATA/IDE disk using SaferaFS2.

· On real PCs: set SATA mode to IDE/Compatibility, then run lsblk and fsinfo to confirm the disk is detected.
· USB sticks are used for booting only (there is no USB storage driver). Without an ATA disk, the system runs in RAM and nothing is saved.
· mkfs <disk> -y formats SaferaFS2 on a disk (it erases the SaferaFS2 area starting at 1 MB).
· Supported disk: ATA primary master, LBA28 (up to ~128 GiB). Disks reporting an ATAPI/SATA/AHCI signature are not supported.

Arabic language support

The system supports UTF-8, Arabic contextual shaping (letter joining), and simplified bidirectional (bidi) text. It works in the browser, the shell, and the applications. The Arabic font is embedded (derived from GNU Unifont).

Built-in applications

· calc — calculator (mouse or keyboard)
· paint — simple mouse paint program
· snake — classic snake game
· cube — rotating 3D cube (integer math)
· clock — analog + digital clock (RTC)
· sysinfo — live system information
· browser — graphical browser (HTML/CSS, seros://, file://, http://, https://)

If it does not boot

Note the last message on screen:

· "Disk read error" → try another USB port or stick, or write it as a DD image.
· Blank screen → CSM/Legacy mode is off in the BIOS.
· Hangs at "Loading..." → try 32-bit mode instead of 64-bit.
· Hard disk not detected → make sure SATA is set to IDE/Compatibility (not AHCI) and the disk is on the Primary Master channel.

Notes from actual testing

· Successfully booted on QEMU 8.x (Legacy BIOS, 32 MB RAM) and on real hardware with an Intel Core i5, BIOS in CSM mode.
· SaferaFS2 works with an 8 GB ATA disk (LBA28).
· The browser opens seros://home and file:// without a network. Browsing http:// requires a supported network card (not all cards have been tested).
· Graphics applications (paint, browser) need more than the minimum RAM (64 MB recommended).

# QEMU
The same applies to the actual hardware, but for operation, type
qemu-system-x86_64 -hda Seros.img -m 256 -vga std -net nic,model=rtl8139 -net user
# safbesic
this is OS language 
Files end in .saf    run: safbesic file.saf  (or run file.saf, play name)    edit: edit file.saf (Ctrl+S save, Ctrl+R run)

BASICS            let x = 5    x += 1    print "a", x    # comment
CONTROL           if c { } else { }   while c { }   for i = 1 to 10 step 2 { }   break   continue
FUNCTIONS         fn add(a, b) { return a + b }
LISTS / TEXT      [1,2,3]  a[0]  push pop len array(n,v)   substr find upper lower chr ord str int hex
OPERATORS         + - * / %  == != < > <= >=  && || !  & | ^ << >>   hex numbers 0xFF
GRAPHICS          clear fill frame line circle disc text pixel rgb width height flip
INPUT             key() mousex() mousey() mouse() input("prompt")   (the mouse cursor moves while a program runs)
FILES             readfile writefile ls isdir exists fsize delete mkdir   fetch("http://...")
SYSTEM CONTROL    sys("any shell command")   theme("dark")   lang(1)  reboot()  shutdown()  bits()  heap()
LOW LEVEL         peek8/16/32(addr)  poke8/16/32(addr,value)  inb/inl(port)  outb/outl(port,value)
Careful: poke and outb talk to the hardware directly. A wrong address can crash the computer.
Example: sys("theme blue")  poke8(0xB8000, 65)   print inb(0x60)
