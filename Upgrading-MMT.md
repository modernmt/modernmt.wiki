Upgrading MMT means to update your MMT software to a new released version.  
After updating your software, if you want to keep working with your already existing MMT engines, created and trained with an older MMT version, it might be necessary to port them too to the new version.  
Please note that some old MMT engines might not be compatible with new MMT software: before upgrading your MMT software, please check the [engines compatibility paragraph](https://github.com/ModernMT/MMT/wiki/upgrading-mmt#compatibility).   
   
&nbsp; 
  
# Compatibility

The latest MMT software version is *2.0.2*.
- **2.x.x engines** are directly compatible with *2.0.2* engines.
- **0.x.x and 1.x.x engines** are not compatible with the latest MMT version, due to the switch from phrase-based to *neural decoder*.
- **15.0.1 engines** are not compatible with the latest MMT version, but they can be ported to 1.x.x MMT versions: execute ModernMT/extras/compatibility/model-port script on the engines you want to update, after upgrading your MMT software; 

&nbsp;  
  

# Upgrading MMT software
  
The **safest path** to upgrade your MMT software is to install the new version from scratch.  
Please note that *this will not erase your old MMT software and engines*.  
 
## Upgrading MMT from binaries 
If you want to install your new MMT software version from binaries you can download it from [the releases page](https://github.com/ModernMT/MMT/releases) and then extract its files:
  
```
tar xvfz mmt-<version-number>.tar.gz
cd mmt
```
  
For more information, you can check the [install from binaries](https://github.com/ModernMT/MMT/blob/master/INSTALL.md#option-2---install-binaries-on-your-server) section in the install page.  
  
*In case you encounter issues while upgrading your MMT software from binaries, you may try to [upgrade from source](https://github.com/ModernMT/MMT/wiki/upgrading-mmt#upgraging-mmt-from-source)*
  
  
## Upgrading MMT from source
If you want to install your new MMT software version from sources, you can clone the repository and initialize its submodules:  
```
git clone https://github.com/ModernMT/MMT.git ModernMT
cd ModernMT
git submodule init
git submodule update
```
  
After that, download and compile MMT submodules:
```
cd vendor
./compile
cd ..
```
  
Finally build your MMT distribution:  
```
cd src
mvn clean install
cd ..
```

For more information, you can check the [install from source](https://github.com/ModernMT/MMT/blob/master/INSTALL.md#option-3---install-sources-on-your-server) section in the install page.
  
&nbsp;  
  
# Porting old engines to the latest MMT version

The MMT engine porting process depends on the version your MMT engines were originally created and trained. 

## Porting 2.x.x engines
2.x.x engines are directly compatible with the latest MMT release.

## Porting 1.x.x engines
1.x.x engines are not compatible with the latest MMT release, due to the switch from phrase-based decoder to *neural decoder*.

## Porting 15.0.1 engines   
15.0.1 engines are not compatible with the latest MMT release. They can however be ported to version 1.x.x but can be ported to this version.

To perform the porting, after upgrading your MMT software to the latest version just execute the script *<new_mmt_version_home>/extras/compatibility/model-port* on the engines you want to update:

```
<new_mmt_version_home>/extras/compatibility/model-port 
                                             -e <engine_name> 
                                             --old-mmt-home <your_old_mmt_home> 
                                             --new_mmt_home <your_new_mmt_home>
```

You should now find your upgraded engine in the new MMT home under the *engines* folder.
It is ready to undergo ```./mmt create``` and ```mmt start``` commands.

  
## Porting 15.0.0 or older engines   
15.0.0 engines or older are not compatible with the latest MMT software and can not be updated.
  
&nbsp;  
   
# MMT engine backup
To backup your old MMT engines before removing your old MMT software, just copy the *engines* folder from your old MMT home to another path in your filesystem.
  
&nbsp; 
   
# Uninstall your old MMT software
To uninstall your old MMT software, along with all your old MMT engines, just delete your old MMT home from your filesystem. 