**Reccomended PuTTY Settings For Consoling In** 
* *Note: Make sure to install from your distro's native repo as third party repos such as Flatpak may have issues with device permissions which will cause PuTTY to be unable to detect your console cable.* 
* Plug in your console cable, then use `dmsg | grep USB` to which port the console cable is using. Make sure to run Putty with elevated priveleges so that it can access the cable device.
* *Note Note: Copied from Prof. Ginter*
```
Serial Line to Connect: Check with dmesg or similar
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
```

**Resetting Router With Passcode** 
* *Note: Copied from Prof. Ginter* 
```
- Have Putty or some other terminal program running on port connected to the router console cable
- As router starts to boot send a break signal (Ctrl-Break on Putty)
- This should put the router in ROMMON mode. 
- Type confreg 0x2142  This sets a bit in the router to bypass the startup configuration
- Type reset to reboot the router. 
- Respond no to all startup questions
- Type enable  to get into privileged mode
- Get the startup configuration into memory: copy startup-config running-config
- Enter configuration mode by typing: configure terminal
- Set a password by typing enable secret aSecretPassword
- Put the configuration register back to boot from startup: config-register 0x2102
- Save your password: copy running-config starup-config
- You can now reboot or restart your router.
```

