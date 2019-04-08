# Create your first USB Host Application

## Overview
The purpose of this tutorial is to show you how to create a MPLAB® Harmony 3 project that uses the MPLAB® Harmony File System to create a file on a USB Mass Storage Device (eg: USB Pen Drive).  The application will provide a LED indication when the file create process has completed. 

This tutorial focuses on using the interoperable MPLAB® Harmony USB Host stack and Harmony File System service in your application.

## Software Setup

The instructions in this tutorial assume that you have already installed following software.
* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator](https://www.microchip.com/mplab/mplab-harmony)
* [MPLAB® Harmony](https://www.microchip.com/mplab/mplab-harmony)

## Hardware Setup
 The following tools are available to program and debug the application on the target hardware. 
 * [MPLAB® ICD4]( https://www.microchip.com/DevelopmentTools/ProductDetails/DV164045) + ICD4/PICKIT 4 Target Adapter Board using JTAG interface.
 * Embedded Debugger ([EDBG](http://ww1.microchip.com/downloads/en/devicedoc/atmel-42096-microcontrollers-embedded-debugger_user-guide.pdf)).
 
The following development boards can be used to develop USB applications for the respective device families. Instructions in this guide are applicable to any of these developement boards. Hardware settings are board dependant and may vary between boards.
 * [SAME70 Xplained Ultra](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113)
 * [SAMD21 Xplained PRO](https://www.microchip.com/DevelopmentTools/ProductDetails/ATSAMD21-XPRO)
 * [SAME54 Xplained PRO](https://www.microchip.com/developmenttools/ProductDetails/ATSAME54-XPRO)
 * [PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit](https://www.microchip.com/Developmenttools/ProductDetails/DM320007)
 * [PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010-C)

 Refer to the following section in the USB Help document to configure the Hardware for this application.  
* [Configuring the Hardware](https://microchip-mplab-harmony.github.io/usb/00065.html)
 
## Creating a new project
 Follow these steps to create, generate, build and flash a USB MSD Host application.
1. Open the **MPLAB® X IDE**.
 1. Create a New Project by clicking the New Project icon ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/btn_new_project.png) or by selecting File > **New Project**.
 1. In the New Project window select 32-Bit MPLAB® Harmony 3 Project and click **Next**
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step1.png)

 **Note:** MPLAB® Harmony 3 Project option will be displayed only if the MPLAB® Harmony 3 Configurator plug-in is installed. This plug-in must be installed before performing the rest of these steps.
 1. Enter the path to the folder in which the MPLAB Harmony 3 packages are downloaded, in the Framework Path.
 ![Microchip Technology](images/Create-your-first-usb-host-msd-application/create_project_mplabx_framework_selection.png)
 1. In the Project Setting dialog window, fill in and/or select the information needed as follows:
    * Location: Create a "msd_basic" folder in the location of your choice.
    * Folder: Project Folder name i.e. "usb_host_msd".
    * Name: Project Name i.e. "usb_host_msd".
    * Path: Selecting the above fields automatically populates the "Path".
    * Click **Next**.  
![Microchip Technology](images/Create-your-first-usb-host-msd-application/create_project_mplabx_project_settings.png)

 1. In the Configuration Settings dialog window, fill in or select the information needed as follows:
    * Target Device: Use the below table to chose the target device part number based on the development board that you are using.  

       | Target Board    | Target Device                                                |
       |-----------|------------------------------------------------------------|
       | SAME70 Xplained Ultra       | ATSAME70Q21B            |
       | SAMV71 Xplained Ultra     | ATSAMV71Q21B                            |
       | SAM D21 Xplained Pro       | ATSAMD21J18A                      |
       | SAM E54 Xplained Pro     | ATSAME54P20A                             |
       | PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit | PIC32MZ2048EFH144                               |
       | PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit (Crypto) | PIC32MZ2064DAS169                      |
    * Click **Finish**.  
      ![Microchip Technology](images/Create-your-first-usb-host-msd-application/create_project_mplabx_device_selection.png)
 1. The "Window Manager Selection Dialog" will appear when a Harmony 3 project is created for the first time. The "Standalone" or "Native" options are available  for selection depending upon preference. Selecting "Standalone" option opens the MHC in a seperate window. Selecting "Native" option opens the MHC as a window within the MPLAB® X IDE.
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step5.png)
 1. When the Configuration Database Setup dialog appears, click "Launch" as shown below to open MPLAB® Harmony Configurator plug-in.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step6.png)
 1. If the above dialog window doesn't appear, then MHC can be launched by selecting MPLAB® Harmony 3 Configurator under **Tools -> Embedded**.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step7.png)
 1. The following screen capture shows the Standalone Harmony 3 configurator window. This contains the following views.
    * Available Components
    * Active Components
    * Project Graph
    * Configuration Options
    * Console Window.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step9.png)
 1. Go to **File -> Save State** and select the appropriate project configuration path to save the current configuration.  
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step8.png)

## Adding Board Support Package to the Project Graph
 1. Depending upon the application needs, necessary components can be added from **Available Components**. Go to **Available Components -> Board Support Packages (BSPs)** and double click 
 on the target board specific Board Support Package for the target. Below example shows the BSP selection for the SAME70 Xplained Ultra board. 
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step10.png)
## Add USB Stack and dependent Components 
1. In this step, the MSD client driver will be added to the project. Go to **Libraries -> USB -> Host Stack** and double click on the **MSD Client Driver**. All dependent components will be activated  and automatically added to the project graph.   
   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_add_msd.png)

1. MHC will request confirmation from the user before activating each dependent component. Click **Yes** when MHC requests confirmation for the **USB Host Layer** Component.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_confirm_host.png)

1. Click **Yes** when MHC requests confirmation for the **Core** Component.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_confirm_core.png)

1. This example does not use FreeRTOS. Click **No** when MHC requests confirmation for the **FreeRTOS** Component.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_confirm_rtos.png)

1. Click **Yes** when MHC requests confirmation for the **TIME(sys_time)** Component.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_confirm_time.png)

1. Click **Yes** when MHC requests confirmation for the **USB High/Full Speed Driver** Component.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_confirm_driver.png)

1. Add the **Timer** Peripheral Library. The example below uses **TC0** peripheral instance. Right Click on the **TIME** component **TMR** dependency and select **TC0** from the **satisfiers** list. 
   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_timer_plib.png)

1. Add **File System** component to the project graph. Right click on **MSD Client Driver** capability **DRV_MEDIA** and select **FILE SYSTEM** from the **Consumers** list. 
   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_fs.png)

   
## Configure File System 
 1. Select **FILE SYSTEM** component project graph by left clicking on it. This should open up the File System configurations on the **Configuration Options** window.   
    * Enable **Auto Mount Feature**
    * Change **Media Type** to **SYS_FS_MEDIA_TYPE_MSD**
    ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_fs_config.png)
   
## Configure Heap Memory 
1. The USB Host Stack requires heap for its operation. Use the tool to allocate heap for the project. The amount of heap should accommodate the maximum expected size of the Configuration Descriptor multiplied by the number of devices to be supported. For this project, we set this to 500 bytes. 

   In the MHC project graph select **System** component and in the **Configuration Pptions** window navigate to **Device & Project Configuration** -> **Tool Chain Selections** -> **XC32 Global Options** -> **Linker** -> **General** -> **Heap Size**. Set the Heap Size to 500 Bytes for this application.  
   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/mhc_heap.png)

## Configure the I/O Pins
Selecting a **BSP** for a board assigns and configures the IO pins required by the board. Go to **Tools -> Pin Configuration** to see the configuration of all the pins.  
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step16.png)

 1. **SWITCH, LED1, LED2** are available for **SAM E70 Xplained Ultra Board**.    
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step17.png)

 1. Pins Settings for **SAMD21 Xplained Pro Board**
   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/samd21_xpro_pin_settings.png)

 1. Pins Settings for **SAM E54 Xplained Pro Board**.
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step53.png)
  
## Configure the Clock
Go to **Tools -> Clock Configuration** to view the **Clock Diagram** for the selected MCU part.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step18.png)

### SAM E70 Xplained Ultra Board
The **Clock diagram** has a basic clock enabled in order to run the CPU at reset. For **SAM E70 Xplained Ultra Board** the **External Oscillator** is enabled and it generates **12MHz**. This is fed as reference to **PLLA Clock** which in turn generates **300MHz**. The **Master Clock Controller** generates **Master Clock (MCK = 150MHz), SysTick External Clock (SysTick = 150MHz) and Processor Clock (HCLK = 300MHz)**.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step19.png)

### SAM D21 Xplained Pro Board
   1. The USB application needs a **48MHz** clock for functioning. In this example the **DFLL** will be used in Open Loop mode to generate **48MHz**. The clock configurations to be done are as follows.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step47.png)
   
   1. The peripheral clock for USB peripheral should be enabled for functioning of USB module. It can be enabled by opening the **Peripheral Clock Configuration** and selecting appropriate GCLK source for USB peripheral.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step48.png)
### SAM E54 Xplained Pro Board
The USB application would need **48MHz** clock for functioning. The **FDPLL0** will be configured to generate **96MHz** for the **CPU** and divide it using one of the **GCLK** generators to generate the **48MHz** clock needed by the USB Controller. Steps to be followed are as given below:

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step49.png)
   
   1. Enable the **XOSC32K** needed as reference for **FDPLL**. Check the boxes and select **CRYSTAL** from the drop box. The output of **XOSC32K** shows **32,768Hz**.
   1. Enable the **FDPLL0** by selecting the check box.
   1. Select the clock reference for **FDPLL0** as **XOSC32K**.
   1. The output of reference mux shows **32,768Hz**.
   1. Click **Auto Calculate** to show the **FDPLL Auto Settings Calculation**.
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50.png)
   1. Select the desired FDPLL output frequency (**96MHz**).
   1. Check if the LDR Integer part and LDR Fractional part gets auto populated to generate desired FDPLL Output Frequency. Click **Apply** and move to the **clock easy view** window.
   1. Verify that **FDPLL0** output gets modifed to **96MHz**.
   1. Select the FDPLL0 as source clock for **GCLK0**.
   1. Verify that Output of GCLK0 and CPU clock shows **96MHz**.
   1. To generate clock for USB module, the **Main Clock** will setup as source to **GCLK0**. Enable the **GCLK Generator 1**.
   1. Select **FDPLL0** as its source clock.
   1. Modify the **Clock Divider** value to **2** and ensure that **GCLK1** output is **48MHz**.
   1. Open **Peripheral Clock Configuration**.
   1. Enable the USB Peripheral Clock and select the source as **GCLK1**. 
## Generating the code
 1. Go to **Generate -> Generate Code** or click ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step20.png) to generate the code for specified configuration.
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step21.png)
 1. Select the configuration and press **Save** to save the configuration
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step22.png)
 1. Select the **Merge Strategy** as desired and press **Generate**.
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step23.png)
 1. A dialog box (as shown below) showing the progress of the MHC code generation process will appear.
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step24.png)

 1. When the project files are successfully generated, the **Projects** window in **MPLAB® X IDE** will show the project structure with the generated files.

   ![Microchip Technology](images/Create-your-first-usb-host-msd-application/project_files.png)

 1. The basic example project with clock and pin configuration is successfully generated. Press the ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step27.png) button **(Shift + F11)** to compile the code. 

    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step28.png)
    
 1. If the following warning message is seen, either the XC32 compiler is not installed in the PC or the project is not configured to use it. 
 
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step29.png)
    
 1. Go to **File -> Project Properties**.
 
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step30.png)
    
 1. Go to **Configuration -> Compiler Toolchains -> XC32** and select the latest installed version of XC32 compiler. Press **Apply** and then **OK**.
 
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step31.png)

 1. The code is now ready to be compiled. Compile the code and check the Output window. The following message will be seen in the **Output** window if the build is successful.
 
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step32.png)


# Creating a USB Host Application

A basic USB Host MSD project is ready with empty application file. Follow these steps to create a USB Host MSD application.

 1. Add the USB Host Layer and  File System Event Handler functions. 
 1. Register an Event handler with the File System to receive mount/unmount events. 
 1. Register an Event handler with the USB Host Layer and Enable the Bus. Refer to following section in the Harmony help.
      * [Registering Event Handler and Enabling the BUS](https://microchip-mplab-harmony.github.io/usb/00267.html)
 1. The Application must check if USB Bus is Enbaled before proceeding. When the bus is enabled, the application should wait for a Mount event from the File System. The File System will send a mount event to the application when the USB Pen Drive is plugged in to the board and is ready to be accessed by the File System. 
 1. When the File system media mount event is received, the application can now use the File System APIs to open a file and write to it.    
 1. The below files implement a complete USB Host MSD application. The **app.c** and **app.h** files generated by MHC can be readily replaced by these files.
      * [app.c](files/app_usb_host_msd.c)
      * [app.h](files/app_usb_host_msd.h)


# Running the Demonstration
This application demonstrates the use of the MSD Host Class Driver to write a file to USB Flash drive. The application uses the USB Host_layer, MSD class driver and the MPLAB Harmony File System Framework to enumerate a USB Flash drive and to write a file to it.
 1. Open_the MPLAB X IDE project corresponding to the selected hardware. Refer to the Building the Application section for details.
 1. Build the code and program the device.
 1. With the code running, attach a USB Flash drive to the Host connector on the desired starter kit.
 1. The demonstration application will then create a file named file.txt. It will then write the text "Hello World" to this file, and then close the file.
 1. The LED on the selected hardware will indicate the status of the operation. Refer to the Configuring the Hardware instruction for details.
 1. The USB Flash drive can then be attached to a USB Host personal computer to verify the demonstration application operation.
 1. Steps 3 through 6 can be repeated.
 1. If the USB Flash drive already contains a file with the name file.txt, the demonstration application will append the text "Hello World" to the end of the file contents.
 
 
 # References
   * [MPLAB® Harmony Configurator (MHC) User's Guide](https://www.microchip.com/mplab/mplab-harmony) 
   * [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)
   * [MPLAB® X IDE User's Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
      * [User's Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf)
   * [USB Demonstrations Help](https://microchip-mplab-harmony.github.io/usb/frames.html)
