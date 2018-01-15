Upgrading MMT means to update your MMT software to a new released version.  
After updating your software, if you want to keep working with your already existing MMT engines, created and trained with an older MMT version, it might be necessary to port them too to the new version.  
Please note that some old MMT engines might not be compatible with new MMT software: before upgrading your MMT software, please check the [engines compatibility paragraph](https://github.com/ModernMT/MMT/wiki/upgrading-mmt#compatibility).   
  
# Compatibility
The latest MMT software version is *2.3*.

- **2.1 and *2.2* engines** are directly compatible with the latest MMT version.

- **2.0.x engines** are not directly compatible with the latest MMT version, due to changes in the internal decoder models. They can be automatically ported to the latest MMT version following [this step](https://github.com/ModernMT/MMT/wiki/Upgrading-MMT/#porting-20x-engines).

- **0.x.x and 1.x.x engines** are not compatible with the latest MMT version, due to the switch from phrase-based to *neural decoder*.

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
  
# Porting old engines to the latest MMT version

The MMT engine porting process depends on the version your MMT engines were originally created and trained. 

## Porting 2.2 or 2.1 engines
2.2 and 2.1 engines are directly compatible to the last MMT version. As a consequence, after updating the MMT software, 2.2 or 2.1 engines will work fine immediately.

## Porting 2.0.x engines
Starting from version 2.1, our neural models were made a bit different from earlier versions in order to achieve higher performances and translation quality.

To upgrade a 2.0.x engine to version 2.1, all you need to do is to run this command from your mmt home:

`extras/porting/convert_from_v2.0.2_to_v2.1 --engine-path <path to your engine folder>`

For instance:

`extras/porting/convert_from_v2.0.2_to_v2.1 --engine-path engines/default`

You may also need to update your CUDA drivers and PyTorch version. To do this, just follow the corresponding steps in our [installation guide](https://github.com/ModernMT/MMT/blob/master/INSTALL.md).
More in detail, this is the install page section to [update CUDA drivers](https://github.com/ModernMT/MMT/blob/master/INSTALL.md#cuda-drivers-required-for-neural-engine), and this is the section to [update PyTorch](https://github.com/ModernMT/MMT/blob/master/INSTALL.md#pytorch-for-neural-engine-1).

## Porting 1.x.x engines
1.x.x engines are not compatible with the latest MMT release, due to the switch from phrase-based decoder to *neural decoder*.

  
&nbsp;  
   
# MMT engine backup
To backup your old MMT engines before removing your old MMT software, just copy the *engines* folder from your old MMT home to another path in your filesystem.
  
&nbsp; 
   
# Uninstall your old MMT software
To uninstall your old MMT software, along with all your old MMT engines, just delete your old MMT home from your filesystem. 