## 1. Host System Requirements

>Yocto releases tested on Host machine versions

   | Yocto | Host |
   | :--- | :--- |
   | Wrynose | `Ubuntu 22.04` |

>Please ensure you have git installed in your host machine.

    sudo apt-get install git

>Clone work directory repository    
 
    git clone https://git.ti.com/git/arago-project/oe-layersetup.git calixto_workdir
>
    cd calixto_workdir
   
>[!Note]
>
>Select the required `OECONFIG-FILE` variable from the table and use it in the Yocto layer configuration command. 

   | Yocto Release | oeconfig-file Version | `OECONFIG-FILE` |
   | :--- | :--- | :--- |
   | Wrynose | 12.01.00.05.03 | `processor-sdk-wrynose-nongpu-12.01.00.05.03-config.txt` |
 
>Configure Yocto layers.

    ./oe-layertool-setup.sh -f configs/processor-sdk/<OECONFIG-FILE>

>[!Note]
>
>Select the required `YOCTO-VERSION` variable from the table and use it in the repository clone commands. 

   | Yocto Release Name | Yocto Release Number | `YOCTO-VERSION` |
   | :--- | :--- | :--- |
   | Wrynose | 6.0 | `wrynose` |

>Clone Calixto's Meta Layer.

    cd sources
>
    git clone -b {YOCTO-VERSION}  https://github.com/eaglelinuxplatform/meta-calixto-ti.git

>Install the packages required for building the images

    cd meta-calixto-ti
>
    ./install_prerequisites.sh 
>
    cd ../../build
>
    . conf/setenv

>Add Calixto's Meta Layer to Yocto build system configuration

    bitbake-layers add-layer ../sources/meta-calixto-ti                

>Select the required machine from the table below and update the corresponding configuration under "Machine Selection" in the **conf/local.conf** file. 

   | MACHINE | Details |
   | :--- | :--- |
   | `am64x-optima-1gb` | AM64x, 1GB LPDDR4 |

    MACHINE = "am64x-optima-1gb"

## 2.  Building the Reference Image

>Setup the environment: 

    cd  build
>
    . conf/setenv

>[!Note]
>
>Select the required `YOCTO-IMAGE` variable from the table and use it in the bitbake commands. 

   | Image Name | `YOCTO-IMAGE` | Description |
   | :--- | :--- | :--- |
   | Base Image | `calixto-base-image` | Minimal Target Filesystem |
   | Default Image | `calixto-default-image` | Target Filesystem |

>Run the bitbake command to initiate the build process

    bitbake <YOCTO-IMAGE>

## 3. Output Image Location

>Yocto Generated Images will be in the following directory: 

    ls calixto_workdir/build/arago-tmp/deploy/images/<MACHINE>

## 4. Booting

### 4.1 SD Card
> 
> [!IMPORTANT]
> First check whether following file in the image location
> 	
> `<YOCTO-IMAGE>-<MACHINE>.rootfs-<TIMESTAMP>.wic.xz`
> 

>Use `balenaEtcher` or `Win32 Disk Imager` to write the wic image into SD Card

>On Linux the image can also be written with `bmaptool` (replace `/dev/sdX` with the SD card device, check with `lsblk`)

    sudo bmaptool copy <YOCTO-IMAGE>-<MACHINE>.rootfs-<TIMESTAMP>.wic.xz /dev/sdX
 
>Set the boot mode switches to SD card boot, insert the SD Card to the slot in the board and power ON.

## 5. Generate SDK for Application Development

### 5.1 Create the SDK

>Navigate to the working directory, follow the **Setup the Environment** steps, and run the command to create SDK.

    bitbake -c populate_sdk <YOCTO-IMAGE>

### 5.2 Install the SDK

>Execute the SDK installation script and select the appropriate installation directory.

    cd calixto_workdir/build/arago-tmp/deploy/sdk/
>
    ./<SDK-INSTALLER>.sh

>Setup the SDK environment before building applications

    . <SDK-INSTALL-DIR>/environment-setup-aarch64-oe-linux

## 6. **Board power up and booting** ##

   > Connect the power supply to `<POWER-CONNECTOR>`, connect USB cable on serial interface `<UART-CONNECTOR>`

```
Uart settings
--------------------
Console   : main UART0 (ttyS2)
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```

>Expected U-Boot output

```
Model: Calixto AM64x Optima 1GB
DRAM:  1 GiB
```

```
Login details
---------------------
Root Username : root 

```