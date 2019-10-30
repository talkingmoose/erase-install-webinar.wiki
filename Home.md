# Resources for "Reinstall a Clean macOS with One Button" webinar

## startosinstall

The OS X and macOS command line tool for re-installing, upgrading or erasing and installing Macs.
```
'/Applications/Install macOS Catalina.app/Contents/Resources/startosinstall'
```

### usage
```
'/Applications/Install macOS Catalina.app/Contents/Resources/startosinstall' --usage

Usage: startosinstall

Arguments
--license, prints the user license agreement only.
--agreetolicense, agree to the license you printed with --license.
--rebootdelay, how long to delay the reboot at the end of preparing. This delay is in seconds and has a maximum of 300 (5 minutes).
--pidtosignal, Specify a PID to which to send SIGUSR1 upon completion of the prepare phase. To bypass "rebootdelay" send SIGUSR1 back to startosinstall.
--installpackage, the path of a package (built with productbuild(1)) to install after the OS installation is complete; this option can be specified multiple times.
--eraseinstall, (Requires APFS) Erase all volumes and install to a new one. Optionally specify the name of the new volume with --newvolumename.
--newvolumename, the name of the volume to be created with --eraseinstall.
--preservecontainer, preserves other volumes in your APFS container when using --eraseinstall.
--forcequitapps, on restart applications are forcefully quit. This is the default if no users are logged in.
--usage, prints this message.
```

### full erase and install command
```
'/Applications/Install macOS Catalina.app/Contents/Resources/startosinstall' --eraseinstall --agreetolicense --forcequitapps --newvolumename 'Macintosh HD'
```

## softwareupdate

The OS X and macOS command line tool for downloading and installing OS updates. In macOS Catalina, also downloads choice of macOS installers.
```
/usr/sbin/softwareupdate
```

### usage
```
'/usr/sbin/softwareupdate --help

usage: softwareupdate <cmd> [<args> ...]

** Manage Updates:
	-l | --list		List all appropriate update labels (options:  --no-scan, --product-types)
	-d | --download		Download Only
	-e | --cancel-download		Cancel a download
	-i | --install		Install
		<label> ...	specific updates
		-a | --all		All appropriate updates
		-R | --restart		Automatically restart (or shut down) if required to complete installation.
		-r | --recommended	Only recommended updates
	--fetch-full-installer		Install the latest macOS Installer
		--full-installer-version	The version of macOS to install. Ex: --full-installer-version 10.15
	--background		Trigger a background scan and update operation
	--ignore <label> ...	Ignore specific updates
	--reset-ignored		Clear all ignored updates

** Other Tools:
	--dump-state		Log the internal state of the SU daemon to /var/log/install.log
	--evaluate-products	Evaluate a list of product keys specified by the --products option 
	--history		Show the install history.  By default, only displays updates installed by softwareupdate.  
	--all 			Include all processes in history (including App installs) 

** Options:
	--no-scan		Do not scan when listing or installing updates (use available updates previously scanned)
	--product-types <type>		Limit a scan to a particular product type only - ignoring all others
		Ex:  --product-types macOS  || --product-types macOS,Safari 
	--products		A comma-separated (no spaces) list of product keys to operate on. 
	--force			Force an operation to complete.  Use with --background to trigger a background scan regardless of "Automatically check" pref 

	--verbose		Enable verbose output
	--help			Print this help
```

### download latest macOS installer
```
/usr/sbin/softwareupdate --fetch-full-installer
```

### download specific macOS installer
```
/usr/sbin/softwareupdate --fetch-full-installer --full-installer-version 10.15
```

### download specific macOS installer
```
/usr/sbin/softwareupdate --fetch-full-installer --full-installer-version 10.14.6
```

## Content Caching

Caches Apple software downloads including full macOS installers for a network. Useful for lab environments to prevent all Macs from downloading from the Internet. Typically cuts download times by 50% or more.

Enable Content Caching: `Apple menu > System Preferences > Sharing > Content Caching`

Monitor Content Caching: `Applications > Utilities > Activity Monitor.app > Cache tab`

## macOS Catalina - Technical Specifications

`https://support.apple.com/kb/SP803?locale=en_US`

## Regular Expression (regex) to identify Catalina-compatible hardware
```
(MacBookAir[5-8]|MacBookPro(9|1[0-5])|MacPro6|iMac(Pro)?1[3-9]?|MacBook(10|9|8)|Macmini[6-8]),.*
```

Model information: [https://support.apple.com/en-us/HT210222](https://support.apple.com/en-us/HT210222)

Published Date: October 07, 2019

```
pattern matches:

https://support.apple.com/en-us/HT201608

Supported:
MacBook10,1
MacBook9,1
MacBook8,1

Unsupported:
MacBook7,1
MacBook6,1
MacBook5,2
MacBook5,1
MacBook4,1
MacBook3,1
MacBook2,1
MacBook1,1

https://support.apple.com/en-us/HT201862

Supported:
MacBookAir8,2
MacBookAir8,1
MacBookAir7,2
MacBookAir7,2
MacBookAir7,1
MacBookAir6,2
MacBookAir6,1
MacBookAir6,2
MacBookAir6,1
MacBookAir5,2
MacBookAir5,1

Unsupported:
MacBookAir4,2
MacBookAir4,1
MacBookAir3,2
MacBookAir3,1
MacBookAir2,1
MacBookAir1,1

https://support.apple.com/en-us/HT201300

Supported:
MacBookPro15,4
MacBookPro15,3
MacBookPro15,2
MacBookPro15,1
MacBookPro14,3
MacBookPro14,2
MacBookPro14,1
MacBookPro13,3
MacBookPro13,2
MacBookPro13,1
MacBookPro11,5
MacBookPro11,4
MacBookPro12,1
MacBookPro11,3
MacBookPro11,2
MacBookPro11,1
MacBookPro10,1
MacBookPro11,1
MacBookPro10,2
MacBookPro10,1
MacBookPro9,2
MacBookPro9,1

Unsupported:
MacBookPro8,3
MacBookPro8,2
MacBookPro8,1
MacBookPro7,1
MacBookPro6,2
MacBookPro6,1
MacBookPro5,5
MacBookPro5,4
MacBookPro5,3
MacBookPro5,2
MacBookPro5,1
MacBookPro4,1
MacBookPro3,1
MacBookPro2,2
MacBookPro2,1
MacBookPro1,2
MacBookPro1,1

https://support.apple.com/en-us/HT201894

Supported:
Macmini8,1
Macmini7,1
Macmini6,2
Macmini6,1

Unsupported:
Macmini5,3
Macmini5,2
Macmini5,1
Macmini4,1
Macmini3,1
Macmini2,1
Macmini1,1

https://support.apple.com/en-us/HT201634

Supported:
iMac19,2
iMac19,1
iMac18,3
iMac18,2
iMac18,1
iMac17,1
iMac16,2
iMac16,1
iMac15,1
iMac14,4
iMac14,3
iMac14,2
iMac14,1
iMac13,2
iMac13,1

Unsupported:
iMac12,2
iMac12,1
iMac11,3
iMac11,2
iMac11,1
iMac10,1
iMac9,1
iMac8,1
iMac7,1
iMac6,1
iMac5,2
iMac5,1
iMac4,2
iMac4,1
iMac,1

https://support.apple.com/en-us/HT210222

Supported:
iMacPro1,1

https://support.apple.com/en-us/HT202888

Supported:
MacPro6,1

Unsupported:
MacPro5,1
MacPro4,1
MacPro3,1
MacPro2,1
MacPro1,1
```

## Smart Computer Groups

### macOS Catalina Compatible Macs criteria
```
	Operating System Version	greater than or equal		10.9
and	Total RAM MB			more than			4095
and	Boot Drive Available MB		more than			25600
and	Model Identifier		matches regex			(MacBookAir[5-8]|MacBookPro(9|1[0-5])|MacPro6|iMac(Pro)?1[3-9]?|MacBook(10|9|8)|Macmini[6-8]),.*
```

### macOS Catalina App Cached criteria
```
	Application Title	is	Install macOS Catalina.app
and	Application Version	like	15.0
```
