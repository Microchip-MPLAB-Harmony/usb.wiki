# MPLAB Harmony 2 to Harmony 3 USB Application Migration Guide

## Overview
This guide provides a step by step procedure to migrate USB applications from MPLAB® Harmony v2.xx to a v3.x.x framework. There are no API level differences between the MPLAB® Harmony v2.xx and v3.x.x USB Stacks. However, there may be API level changes in other components such as Clock, Timer, Ports etc. There are also differences in the MHC GUI. In order to migrate a USB application from MPLAB® Harmony v2.xx to v3.x.x, the user must recreate the application using MPLAB® Harmony v3.x.x MHC. 

In this document an existing MPLAB® Harmony v2.xx USB Device CDC single com port demonstration is used to show the step by step procedure to migrate to the MPLAB® Harmony v3.x.x framework. This guide demonstrates how to use the MHC to configure various modules such as Clock, Ports, USB Device Layer, USB Controller Driver, and CDC Function driver etc.  


## Hardware Requirements
In this guide, the [PIC32MZ Embedded Connectivity with FPU (EF)](https://www.microchip.com/Developmenttools/ProductDetails/DM320007) Starter Kit  is used to demonstrate how to port a USB application to MPLAB® Harmony v3.x.x. 
![Microchip Technology](images/migration_guide/pic32mz_ef_sk.png)
## Software Setup
 The instructions in this tutorial assume that you have already installed following software.
* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator](https://www.microchip.com/mplab/mplab-harmony)
* [MPLAB® Harmony](https://www.microchip.com/mplab/mplab-harmony)
 
## MPLAB® Harmony v3 Framework Setup
Visit the [MPLAB® Harmony Configurator GitHub Wiki page](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki) and refer to the following sections in the document for detailed help on setting up the MPLAB® Harmony v3 Framework. 
*	[Introduction](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki#introduction) 
*	[Installation](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki#installation)
*	[Using the MHC with the MPLAB® X IDE](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki#using-the-mhc-with-the-mplab-x-ide) 
*	[Selecting MPLAB® Harmony 3 Packages](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki#selecting-mplab-harmony-3-packages)

## Migration Procedure
Migrating a Harmony v2 USB application to Harmony v3 requires the MPLABX project to be recreated with the Harmony v3 MHC. However, there are no changes in the USB application needed as there are no API level changes between Harmony v2 and v3 USB stacks.  This section contains the step by step procedure to migrate an application. 
### About the USB Device CDC Application 
In this migration guide the USB Device CDC example from MPLAB® Harmony v2.06 is used to show how to migrate an application to the MPLAB® Harmony v3.x.x framework. The application path and MPLABX project configuration details are given as follows. 
*	Harmony v2.06 App location: *<v2.06 Installed directory>\apps\usb\device\cdc_com_port_single*
*	MPLABX project Configuration: *pic32mz_ef_sk_int_dyn*

The project implements a bare-metal (no RTOS) Single COM Port CDC USB Device application on the PIC32MZ2048EFH144 device. When connected to a Host PC, this application allows the device to appear like a serial (COM) ports to the host. The LEDs on the demonstration board will indicate the USB state of the device, which is described as follows. 
*	Bus Reset – LED1 and LED2 are ON
*	Configured – LED3 is ON
*	Suspend – LED2 and LED are ON 

Once connected to a terminal on the Host computer, there are two ways to run this example project: 
1.	Typing a key in the terminal window will result in the attached device echoing the next letter. Therefore, if the letter 'b' is pressed, the device will echo 'c'. 
2.	If the push button is pressed, the device will echo "PUSH BUTTON PRESSED" to the terminal window.
### Creating a new project
1.	Open the **MPLAB® X IDE**.
2.	Create a New Project by clicking the New Project icon ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/btn_new_project.png)   or by selecting *File > New Project*.
3.	In the New Project window select 32-Bit MPLAB® Harmony 3 Project, and click *Next*.
![Microchip Technology](images/migration_guide/open_new_project.png)
4.	Enter the path for the folder where the MPLAB Harmony 3 packages are downloaded, in the Framework Path.
![Microchip Technology](images/migration_guide/launch_framework_downloader.png)
5.	In the *Project Setting dialog window*, fill in the information needed as follows:
    * **Location**: Create a *cdc_com_port_single* folder in the location of your choice
    * **Folder**: Project Folder name i.e. *pic32mz_ef_sk*.
    * **Name**: Project Name i.e. *pic32mz_ef_sk*.
    * **Path**: Selecting the above fields automatically populates the *Path*.
    * Click *Next*.

![Microchip Technology](images/migration_guide/project_settings.png)
6.	Type the configuration name *pic32mz_ef_sk*. Select *PIC32MZ2048EFH144* as the *Target Device* and click *Finish*. 
![Microchip Technology](images/migration_guide/Config_settings.png)

7. Harmony v3 allows for modular download, allowing users to select only the modules that are needed for their application. Select the following modules:
    * csp – Chip Support Package (PLIB – Always selected)
    * core – (Drivers, System Service, OSAL)
    * bsp – Board Support Package 
    * usb – USB Stack 

![Microchip Technology](images/migration_guide/Config_database_setup.png)
8.	The following figure shows the Standalone Harmony 3 configurator windows. This contains the following windows:
    * Available Components
    * Active Components
    * Project Graph
    * Configuration Options
    * Console Window.

![Microchip Technology](images/migration_guide/MHC_Windows.png)

### Adding Board Support Package to the Project Graph
1)	Depending upon the application needs, the necessary components can be added from the Available Components window. Go to *Available Components > Board Support Packages (BSPs)* and double click on the PIC32MZ EF Starter Kit BSP. 
![Microchip Technology](images/migration_guide/bsp.png)
2)	The following figure shows how the Board Support package was selected using the Harmony v2 MHC. 
![Microchip Technology](images/migration_guide/h2_bsp.png)
3)	Selecting a BSP for a board, will assign and configure the IO pins required by the board. Go to *Tools > Pin Configuration* to see the configuration of all the pins.
![Microchip Technology](images/migration_guide/pin_config.png)
4)	Open the *Pin Settings* window and view the pins used for LEDs and Switches. There is no action needed on this. 
![Microchip Technology](images/migration_guide/pin_settings.png)
### Configure the Clock
1)	To configure the clock, open the Clock Configuration tool from *MHC > Tools > Clock Configuration*
![Microchip Technology](images/migration_guide/clock_configuration.png)
2)	Select the following clock settings: 
* POSCMOD = EC (External Clock)
* FPLLCK = POSC 
* UPLLFSEL = FREQ_24MHZ
* Using Auto Calculate set the desired frequency to 200MHz.
![Microchip Technology](images/migration_guide/pic32mz_clock_diagram.png) 
### Adding USB Device Components
1. Add the *CDC Function Driver* component to the Project Graph. Adding the CDC Function Driver to the project automatically adds all dependent components such as, *USB Device Layer*, *USB High Speed Driver* and Harmony v3 *Core* components to the project graph. MHC will request user confirmation before auto adding the dependent components. Go to *Available Components > Library > USB > Device Stack* and double click *CDC Function Driver*. In this tutorial do not use FreeRTOS. 
![Microchip Technology](images/migration_guide/cdc_function_driver.png) 
![Microchip Technology](images/migration_guide/auto_activation_usb_device.png)
![Microchip Technology](images/migration_guide/auto_activation_core.png)
![Microchip Technology](images/migration_guide/auto_activation_free_rtos.png)
![Microchip Technology](images/migration_guide/auto_activation_usbhs_driver.png)

2)	Right click on *TIME System Service* Dependencies. This will display a list with all satisfiers available. Select *Core Timer* component from the list. 
![Microchip Technology](images/migration_guide/timer_system_service.png)
3)	After adding all the components necessary for the USB device demo, the Project Graph should look like this. 
![Microchip Technology](images/migration_guide/project_graph_all_components.png)
### Configuring USB Device related Components
Go to Project Graph and select the desired component, and all the available configurations for the component will be visible in the Configuration Options. The fields will be auto populated with default values.
#### Configuring CDC Function Driver:
Select Instance 0 (USB_DEVICE_CDC) in the CDC Function Driver. The user can modify the Endpoint Numbers (Interrupt / Bulk OUT / Bulk IN) in the Configuration Options as per the application requirements.
![Microchip Technology](images/migration_guide/config_cdc_function_driver.png)
#### Configuring USB Device Layer:
Select USB Device Layer and depending upon the number of function drivers selected, the field Number of Functions will be auto populated. Check the box next to Enable SOF Events for the application to get the notification for all SOFs. Select cdc_com_port_single_demo from the drop down box next to Product ID Selection. All other parameters can be left to their default values.
![Microchip Technology](images/migration_guide/config_usb_device.png)
#### Configuring USB High Speed Driver:
Select USB High Speed Driver and the relevant configurations will be visible in the Configuration Options window. Select the desired speed of operation from the dropdown list box next to USB Speed Selection. In this case select High Speed. 
![Microchip Technology](images/migration_guide/config_usbhs_driver.png)

#### MPLAB Harmony v2 USB Device CDC Configuration 
The Harmony v2 USB CDC Function Driver, USB Device Layer, and High-Speed driver are configured as follows: 
![Microchip Technology](images/migration_guide/h2_mhc_config.png) 

### Generating the code
1. Click on *MHC > Generate Code*

![Microchip Technology](images/migration_guide/generate_code.png)

2. Click on *Save* to save the configuration. 
![Microchip Technology](images/migration_guide/save_config.png)
3.	Select the desired Merge Strategy and press *Generate*. 
![Microchip Technology](images/migration_guide/merge_strategy.png)
4)	A dialog box showing the progress of the MHC code generation process will appear as shown in the following figure. 
![Microchip Technology](images/migration_guide/project_generate_status.png)
5)	When the project files are successfully generated, the Projects window in MPLAB® X IDE will show the project structure with the generated files.
![Microchip Technology](images/migration_guide/source_files.png)
### Porting the USB application 
When a basic USB Device CDC project is ready with an empty application file, follow these steps to modify the Harmony v2 application. 
1)	Copy and paste app.c and app.h files from Harmony v2 cdc_com_port_single project to the following path. 
    * "Your Harmony v3 Application directory"/firmware/src*
2)	Modify the Harmony v3 header file includes in the app.h file as follows. 
    *  Change ``` #include "system_config.h" ``` to ``` #include "configuration.h" ```
    *  Change ``` #include "system_definitions.h" ``` to  ``` #include "definitions.h" ```
3)	In app.c file change the attribute ``` APP_MAKE_BUFFER_DMA_READY  ``` to ``` CACHE_ALIGN```. 
4)	In app.c file create new macros as shown below. 

    ``` #define APP_READ_BUFFER_SIZE 512 ```

    ``` #define APP_USB_SWITCH_DEBOUNCE_COUNT_FS 250```

    ``` #define APP_USB_SWITCH_DEBOUNCE_COUNT_HS 1000 ```
    
5)	Replace BSP API calls as shown in the following example. 
    * Replace ``` BSP_LEDOn (APP_USB_LED_1) ``` with ``` LED1_On() ```  
    * Replace ``` BSP_LEDOff (APP_USB_LED_1) ``` with ``` LED1_Off() ``` 
    * ``` BSP_SwitchStateGet (APP_USB_SWITCH_1) ``` with ``` SWITCH1_Get() ```
    * Replace ``` BSP_SWITCH_STATE_PRESSED ``` with ``` SWITCH1_STATE_PRESSED ```

Now the Harmony v3 USB Device CDC application is ready and can be programmed for a PIC32MZ EF Starter kit.  


 # References
   * [MPLAB® Harmony Configurator (MHC) User's Guide](https://www.microchip.com/mplab/mplab-harmony) 
   * [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)
   * [MPLAB® X IDE User's Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
      * [User's Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf)
   * [USB Demonstrations Help](https://microchip-mplab-harmony.github.io/usb/frames.html)
   * [MPLAB Harmony 3 Wiki](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)
   * [MHC User’s Guide Wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
