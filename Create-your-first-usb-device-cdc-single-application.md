# Create your first USB Device Application

## Overview
The purpose of this tutorial is to show you how to create an MPLAB® Harmony 3 project that enumerates as a USB CDC Device. The application demonstrates two-way communication between the USB Device and the USB Host PC. 

This tutorial focuses on using the interoperable MPLAB® Harmony USB Device stack and CDC Function driver in your application.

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
* [Configuring the Hardware](https://microchip-mplab-harmony.github.io/usb/00011.html)
 
## Creating a new project
 Follow these steps to create, generate, build and flash a USB CDC Device application.
 1. Open the **MPLAB® X IDE**.
 1. Create a New Project by clicking the New Project icon ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/btn_new_project.png) or by selecting File > **New Project**.
 1. In the New Project window select 32-Bit MPLAB® Harmony 3 Project and click **Next**
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step1.png)   
 **Note:** MPLAB® Harmony 3 Project option will be displayed only if the MPLAB® Harmony 3 Configurator plug-in is installed. This plug-in must be installed before performing the rest of these steps.
 1. Enter the path to the folder in which the MPLAB Harmony 3 packages are downloaded, in the Framework Path.
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step2.png)
 1. In the Project Setting dialog window, fill in or select the information needed as follows:
    * Location: Create a "cdc_com_port_single" folder in the location of your choice.
    * Folder: Project Folder name i.e. “sam_e70_xult”.
    * Name: Project Name i.e. “cdc_com_port_single_sam_e70_xult”.
    * Path: Selecting the above fields automatically populates the "Path".
    * Click **Next**.
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step3.png)
  1. In the Configuration Settings dialog window, fill in or select the information needed as follows:
     * Target Device: Use the below table to chose the target device part number based on the development board that you are using.

       | Target Board| Target Device                                                |
       |-------------|------------------------------------------------------------|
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
     
  Basic components needed for creating a project has been added. The next step would be to configure the components as per application needs.

## Configure the I/O Pins
Selecting a **BSP** for a board assigns and configures the IO pins required by the board. Go to **Tools -> Pin Configuration** to see the configuration of all the pins.  
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step16.png)

1. **SAM E70 Xplained Ultra Board: SWITCH, LED1, LED2**.   
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step17.png)

1. **SAM V71 Xplained Ultra Board: SWITCH, LED1, LED2**.
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step51.png)

1. **SAM D21 Xplained Pro Board: SWITCH, LED1, LED2**.
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step52.png)

1. **SAM E54 Xplained Pro Board: SWITCH, LED1, LED2**.
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step53.png)

  
## Configure the Clock
Go to **Tools -> Clock Configuration** to view the **Clock Diagram** for the selected MCU part.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step18.png)

### SAM E70 Xplained Ultra Board
The **Clock diagram** has a basic clock enabled in order to run the CPU at reset. For **SAM E70 Xplained Ultra Board** the **External Oscillator** is enabled and it generates **12MHz**. This is fed as reference to **PLLA Clock** which in turn generates **300MHz**. Now, we have the **Master Clock Controller** that generates **Master Clock (MCK = 150MHz), SysTick External Clock (SysTick = 150MHz) and Processor Clock (HCLK = 300MHz)**.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step19.png)

### SAM D21 Xplained Pro Board
   1. The USB application needs a **48MHz** clock for functioning. In this example the **DFLL** will be used in Open Loop mode to generate **48MHz**. The clock configurations to be done are as follows.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step47.png)
   
   1. Enable the **DFLL** by selecting the check box. Select the mode as **Open** from the drop down box. The DFLL output will now show **48MHz**.
   1. Select the **DFLL** as source clock for **GCLK0**.
   1. Verify that the same **48MHz** from **GCLK0** is given as input to **CPU**.
   1. Open **Peripheral Clock Configuration**.  
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step55.png)
   1. Enable the Peripheral Clock for USB and select the source as **GCLK0** and close the window.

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


## Adding USB Device Components

Go to **Available Components -> Library -> USB -> Device Stack** and double click **CDC Function Driver**. This adds all the dependency components to the **Project Graph**. If the project is not going to use FreeRTOS, it need not be added.

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step41.png)
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step42.png)
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step43.png)
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step44.png)
   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step45.png)

After adding all the components necessary for USB device demo, the **Project Graph** should look like this,

   ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step46.png)

## Configuring USB Device related Components
Go to **Project Graph** and select desired component. All the available configurations for the component would be visible in the **Configuration Options**. The fields will be auto populated with default values.

 1. **Configuring CDC Function Driver:**

    Select **Instance 0 (USB_DEVICE_CDC)** in CDC Function Driver. The user can modify the Endpoint Numbers (Interupt / Bulk OUT / Bulk IN) in the **Configuration Options** as per the application need.

    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step36.png)

 1. **Configuring USB Device Layer:**

    Select **USB Device Layer** and depending upon the number of function drivers selected the field **Number of Functions** will be auto populated. Check the box next to **Enable SOF Events** for the application to get the notification for all SOFs. Select **cdc_com_port_single_demo** from the drop down box next to **Product ID Selection**. All other parameters can be left to their default values.
    
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step37.png)

 1. **Configuring USB Controller Driver:**

    Select **USB High Speed Driver** and the relevant configurations will be visible in the **Configuration Options** window. Select the desired speed of operation from the drop down box next to **USB Speed Selection**. In this case we would select **High Speed**. VBUS Sense needs to be enabled manually through GPIO pin. The API to periodically check for VBUS status will be added by checking **Enable VBUS Sense**. By default, the name of GPIO pin will be **USB_VBUS_SENSE**.
    
    ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step38.png)
    **Note:** For a custom board, the user is free to choose any GPIO as USB_VBUS_SENSE. The user has to configure that pin as GPIO IN with Pull-down enabled.

 1. **Configuring I/O Pins**
    
    Following configurations are to be done at the I/O pins for different boards.
    
    **SAM E70 Xplained Ultra Board:**
        
    * PB08 as USB_VBUS_SENSE (GPIO IN with Pull-down enabled)
    * PA11 as SWITCH (GPIO IN with Pull-up enabled)
    * PA05 as LED1 (GPIO OUT Latch High)
      ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step39.png)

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

      ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step25.png)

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


# Creating a USB CDC Device Application

A basic USB Device CDC project is ready with empty application file. Follow these steps to create a USB CDC Device application.

 1. [Registering USB Device Layer Event Handler](https://microchip-mplab-harmony.github.io/usb/00200.html)
 1. [Handling USB Device Layer Events](https://microchip-mplab-harmony.github.io/usb/00211.html)
 1. [Registering CDC Function Driver Event Handler](https://microchip-mplab-harmony.github.io/usb/00184.html)
 1. [Scheduling a Read Reqeust to the CDC Function Driver](https://microchip-mplab-harmony.github.io/usb/00192.html)
 1. [Scheduling a Write Reqeust to the CDC Function Driver](https://microchip-mplab-harmony.github.io/usb/00193.html)

The below files implement a complete USB Device CDC application. The **app.c** and **app.h** files generated by MHC can be readily replaced by these files.

   * [app.c](files/app.c)
   * [app.h](files/app.h)

# Running the Demonstration
 This demonstration creates a USB device that enumerates as a serial (COM) port on the host. Do the following to run this demonstration:
 1. First compile and program the target device. While compiling, select the appropriate MPLAB X IDE project based on the demonstration board.
 1. Attach the device to the host. If the host is a personal computer and this is the first time you have plugged this device into the computer, you may be prompted for a .inf file.
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/found_new_hardware.png)
 1. Select the "Install from a list or specific location (Advanced)" option. Specify the <install-dir>/usb/apps/device/cdc_com_port_single/inf directory.
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/cdc_com_port_single_figure_1.png)
 1. Once the device is successfully installed, open up a terminal program, such as HyperTerminal and select the appropriate COM port. On most machines this will be COM5 or higher. Set the communication properties to 9600 baud, 1 Stop bit and No parity, with Flow Control set to None.
 1. The LEDs on the demonstration board will indicate the USB state of the device, as described in the Configuring the Hardware section.
 1. Once connected to the device, typing a key in the terminal window will result in the attached device echoing the next letter. Therefore, if the letter 'b' is pressed, the device will echo 'c'.
 
   **Note:**
   *Some terminal programs, like HyperTerminal, require users to click the disconnect button before removing the device from the computer. Failing to do so may result in having to close and open the program again to reconnect to the device.*


## **References**
 1. [MPLAB® Harmony Configurator (MHC) User’s Guide](https://www.microchip.com/mplab/mplab-harmony) 
 1. [Create your first peripheral library project](https://github.com/Microchip-MPLAB-Harmony/csp/wiki/Create-your-first-peripheral-library-project)
 1. [MPLAB® X IDE User’s Guide](https://www.microchip.com/mplab/mplab-x-ide) see Documentation section at bottom of the page.
      * [User’s Guide direct download](http://ww1.microchip.com/downloads/en/DeviceDoc/50002027D.pdf) 
 1. [MPLAB Harmony 3 Wiki](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)
 1. [MHC User’s Guide Wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
 1. [USB Demonstrations Help](https://microchip-mplab-harmony.github.io/usb/frames.html)