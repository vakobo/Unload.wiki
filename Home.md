Welcome to the Unload wiki!   
The purpose of this tool is load & unload DOS drivers for USB flash disks (USBASPI.SYS and DI1000DD.SYS) unlimited number of times. In this way we can change USB flash disks w/o rebooting.   
Instead of using CONFIG.SYS for loading drivers you must use batch file with something like:   
   devload /h usbaspi.sys /e   
   devload /h di1000dd.sys   
Key /e is for EHCI; /o for OHCI; /u for UHCI   
Unload tool is tested with USBASPI.SYS version 2.27 and 2.27x (YAYA DIY)