# Create your first USB Device Application

## Overview
The purpose of this tutorial is to show you how to create an MPLAB® Harmony 3 project that enumerates as a USB CDC Device. The application demonstrates two-way communication between the USB Device and the USB Host PC. 

This tutorial focuses on using the interoperable MPLAB® Harmony USB Device stack and CDC Function driver in your application.

## Software Setup

To continue with this 'Getting Started' it is necessary to have the following software installed.
* [MPLAB® X Integrated Development Environment (V5.20 or higher)](https://www.microchip.com/mplab/mplab-x-ide)
* [MPLAB® XC32/32++ C Compiler (V2.20 or higher)](https://www.microchip.com/mplab/compilers)
* [MPLAB® Harmony Configurator (V3.3.0.1 or higher)](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

An introduction to Harmony 3 and steps to develop first Project is available in the [MHC wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki) page.

Following Harmony repos are needed to develop USB applications. CMSIS-FreeRTOS repo will be needed only if the application is FreeRTOS based.
* [core (V3.40 or later)](https://github.com/Microchip-MPLAB-Harmony/core)
* [csp (V3.40 or later)](https://github.com/Microchip-MPLAB-Harmony/csp)
* [bsp (v3.40 or later)](https://github.com/Microchip-MPLAB-Harmony/bsp)
* [usb (v3.40 or later)](https://github.com/Microchip-MPLAB-Harmony/usb)
* [CMSIS-FreeRTOS (v3.40 or later)](https://github.com/ARM-software/CMSIS-FreeRTOS)

**Note:**
1. The steps to clone/download the repos are available in the [MHC wiki](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki) page. 
1. It is advisable to have the latest versions of IDE, Compilers and Harmony Configurator installed before starting on any application development. 

## Hardware Setup

 The following tools are available for programming and debugging the application on the target hardware. 
 * [MPLAB® ICD4]( https://www.microchip.com/DevelopmentTools/ProductDetails/DV164045) + ICD4/PICKIT 4 Target Adapter Board using JTAG interface.
 * Embedded Debugger ([EDBG](http://ww1.microchip.com/downloads/en/devicedoc/atmel-42096-microcontrollers-embedded-debugger_user-guide.pdf)).
 
The following development boards can be used to develop USB applications for the respective device families. Instructions in this guide are applicable to any of these developement boards. Hardware settings are board dependant and may vary between boards.
 * [SAME70 Xplained Ultra](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113)
 * [SAMV71 Xplained Ultra](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/ATSAMV71-XULT)
 * [SAMA5D2 Xplained Ultra](https://www.microchip.com/Developmenttools/ProductDetails/ATSAMA5D2C-XULT)
 * [SAMD21 Xplained Pro](https://www.microchip.com/DevelopmentTools/ProductDetails/ATSAMD21-XPRO)
 * [SAME54 Xplained Pro](https://www.microchip.com/developmenttools/ProductDetails/ATSAME54-XPRO)
 * [PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit](https://www.microchip.com/Developmenttools/ProductDetails/DM320007)
 * [PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010-C)

### Jumper Settings:    

| Target Board                                                          | Jumper Settings |
|-----------------------------------------------------------------------|-----------------|
| SAME70 Xplained Ultra                                                 | To Be Added...  |
| SAMV71 Xplained Ultra                                                 | To Be Added...  |
| SAM D21 Xplained Pro                                                  | To Be Added...  |
| SAM E54 Xplained Pro                                                  | To Be Added...  |
| PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit               | To Be Added...  |
| PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit (Crypto) | To Be Added...  |

## Creating a new project  

 Follow these steps to create, generate, build and flash a USB CDC Device application. 

 1. Open the **MPLAB® X IDE**.

 1. Create a New Project by clicking the New Project icon ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/btn_new_project.png) or by selecting File > **New Project**.
 
 1. In the New Project window select 32-Bit MPLAB® Harmony 3 Project and click **Next**   
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step1.png)   
**Note:** MPLAB® Harmony 3 Project option will be displayed only if the MPLAB® Harmony 3 Configurator plug-in is installed. This plug-in must be installed before performing the following steps.

 1. Enter the path to the folder in which the MPLAB Harmony 3 packages are downloaded, in the Framework Path.  
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step2.png)   
**Note:** If no valid MPLAB® Harmony 3 repos are available in the selected path, the error message ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step2a.png) will be seen on the New Project dialog. MPLAB® Harmony 3 repos can be downloaded from github by clicking the button **Launch Framework Downloader**. More details on steps to download are available [here](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki).

 1. In the Project Setting dialog window, fill in or select the information needed as follows:
    * Location: Create a project folder in the location of your choice. In this getting started,  we will use **cdc_com_port_single**. This will be the root folder inside which the project folder will be created.
    * Folder: Give a project folder name of your choice. In this getting started we will use “sam_e70_xult”. Project folder will be specific to a configuration, so it is adviceable to give a unique name that can identify the configuration.
    * Name: This will be the desired project name. In MPLAB® Harmony 3 demo examples, the Project Name will be combination of project root folder and project name. i.e. “cdc_com_port_single_sam_e70_xult”. We will choose the same here in this demonstration.
    * Path: Selecting the above fields automatically populates the **Path**.
    * For visual experience on how the project name/folder would appear, click **Show Visual Help**.
    * Click **Next**.   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step3.png)

 1. In the Configuration Settings dialog window, fill in the desired **Configuration Name** and select the **Target Device**. Use the below table to chose the target device part number based on the development board that is used. In this demo we will be using **ATSAME70Q21B**.   
      | Target Board                                                          | Jumper Settings   |
      |-----------------------------------------------------------------------|-------------------|
      | SAME70 Xplained Ultra                                                 | ATSAME70Q21B      |
      | SAMV71 Xplained Ultra                                                 | ATSAMV71Q21B      |
      | SAM D21 Xplained Pro                                                  | ATSAMD21J18A      |
      | SAM E54 Xplained Pro                                                  | ATSAME54P20A      |
      | PIC32MZ Embedded Connectivity with FPU (EF) Starter Kit               | PIC32MZ2048EFH144 |
      | PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit (Crypto) | PIC32MZ2064DAS169 |   
      ![Microchip Technology](images/Create-your-first-usb-host-msd-application/create_project_mplabx_device_selection.png)   

 1. The **Window Manager Selection Dialog** will appear when a Harmony 3 project is created for the first time. The **Standalone** or **Native** options are available  for selection depending upon user preference. Selecting **Standalone** option opens the MHC in a seperate window. Selecting **Native** option opens the MHC as a window within the MPLAB® X IDE. In this demonstration, the screenshots shown will pertain to **Standalone** mode.   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step5.png)  
 **Note:** The selection between **Standalone** or **Native** can be modified at any point of time by going to **Tools -> Options -> Plugins -> MPLAB® Harmony Configurator 3 -> Window Manager**. Depending upon the selection made in the **Framework Launch Path**, the **MPLAB Harmony Launcher** dialog may or may not appear.   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step5a.png)    
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step5b.png)    

 1. The next dialog would be **Configuration Database Setup**. This dialog lists the available repos in the selected **MPLAB® Harmony 3** folder. The repos **core, csp, bsp and usb** should be listed here. **CMSIS-FreeRtos** repo will be needed only for developing FreeRTOS based application. The version of repo to be used for development can be selected using the drop down menu as shown in the image. The user should ensure the compatibility of the combination of repo versions selected, by looking into the release notes of the respective version. When the desired versions are selected, click **Launch** to open MPLAB® Harmony Configurator plug-in.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step6.png)  

 1. If the above dialog window doesn't appear, then MHC can be launched by selecting MPLAB® Harmony 3 Configurator under **Tools -> Embedded**.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step7.png)      

 1. The following screen capture shows the **Standalone MPLAB® Harmony 3 configurator** window. It contains the following views.
    * Available Components
    * Active Components
    * Project Graph
    * Configuration Options
    * Console Window.      
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step9.png)   

 1. Go to **File -> Save State** and select the appropriate project configuration path to save the current configuration.     
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step8.png)

## Adding Board Support Package to the Project Graph

 1. Depending upon the application, necessary components can be added from **Available Components**. Go to **Available Components -> Board Support Packages (BSPs)** and double click 
 on the target board specific Board Support Package for the target. Below example shows the BSP selection for **SAME70 Xplained Ultra** board.  
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step10.png)     
     
## Configure the I/O Pins

Adding the **BSP** for a board assigns and configures the IO pins for some of the basic components (like LED, SWITCH) required by the board. Go to **Tools -> Pin Configuration** to configure the pins.   
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step16.png)

Basic set of pins that are to be configured for developing a USB device application are LED, Switch, USB DP/DM, etc. The below screen capture shows the necessary configurations needed for the pins of respective boards. Depending on the board used, the user needs to add the following configurations.    
 1. **SAM E70 Xplained Ultra Board: SWITCH, LED1, LED2**.   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step17.png)

 1. **SAM V71 Xplained Ultra Board: SWITCH, LED1, LED2**.   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step51.png)

 1. **SAM D21 Xplained Pro Board: SWITCH, LED1, LED2**.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step52.png)

 1. **SAM E54 Xplained Pro Board: SWITCH, LED1, LED2**.  
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step53.png)    
  
## Configure the Clock

Go to **Tools -> Clock Configuration** to view the **Clock Diagram** for the selected MCU part. The **Clock diagram** has a basic clock enabled in order to run the CPU at reset. Other clocks needed for the application should be configured manually. The USB application needs a **48MHz** for Full-Speed operation (**480MHz** if High-Speed operation) clock for functioning. Following section shows the steps and screen captures of clock configurations for different development boards.   
![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step18.png)     

### SAM E70 Xplained Ultra Board    

      Clock configuration demonstrated in screen captures:   
      | Clock Name                                      | Frequency  |
      |-------------------------------------------------|------------|
      | Main External Crystal Oscillator - MAINCK       | 12MHz      |
      | PLLA Clock - PLLACK (MAINCK as Reference)       | 300MHz     |
      | UPLL Clock - UPLLCK (MAINCK as Reference)       | 480MHz     |
      | USB FS Clock (UPLLCK as Source)                 | 48MHz      |
      | USB HS Clock (UPLLCK as Source)                 | 480MHz     |
      | Processor Clock - HCLK                          | 300MHz     |   

 1. In **SAM E70 Xplained Ultra Board** the **External Oscillator** is enabled and it generates **12MHz MAINCK**. 
 1. **PLLA Clock** is enabled and it generates **300MHz**. **MAINCK** is used as reference clock. 
 1. **UPLL Clock** is enabled and it generates **480MHz** using the **12MHz** as reference clock. This is used as source clock for generating **USB FS and HS Clocks**. 
 1. We have the **Master Clock Controller** that generates **Master Clock (MCK = 150MHz), SysTick External Clock (SysTick = 150MHz) and Processor Clock (HCLK = 300MHz)**.    
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step19.png)     

### SAM V71 Xplained Ultra Board    

      Clock configuration demonstrated in screen captures:   
      | Clock Name                                      | Frequency  |
      |-------------------------------------------------|------------|
      | Main RC Oscillator - MAINCK                     | 12MHz      |
      | PLLA Clock - PLLACK (MAINCK as Reference)       | 300MHz     |
      | UPLL Clock - UPLLCK (MAINCK as Reference)       | 480MHz     |
      | USB FS Clock (UPLLCK as Source)                 | 48MHz      |
      | USB HS Clock (UPLLCK as Source)                 | 480MHz     |
      | Processor Clock - HCLK                          | 300MHz     |   

 1. In **SAM V71 Xplained Ultra Board** the **Main RC Oscillator** is enabled and it generates **12MHz MAINCK**. 
 1. **PLLA Clock** is enabled and it generates **300MHz**. **MAINCK** is used as reference clock. 
 1. **UPLL Clock** is enabled and it generates **480MHz** using the **12MHz** as reference clock. This is used as source clock for generating **USB FS and HS Clocks**. 
 1. We have the **Master Clock Controller** that generates **Master Clock (MCK = 150MHz), SysTick External Clock (SysTick = 150MHz) and Processor Clock (HCLK = 300MHz)**.    
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step19a.png)     

### SAM D21 Xplained Pro Board   

      Clock configuration demonstrated in screen captures:   
      | Clock Name                                      | Frequency  |
      |-------------------------------------------------|------------|
      | Internal Oscillator - OSC8M                     | 8MHz       |
      | GCLK Generator 1 - GCLK1 (OSC8M as source)      | 1MHz       |
      | Fractional DPLL - FDPLL (GCLK1 as reference)    | 48MHz      |
      | GCLK Generator 0 - GCLK0 (FDPLL as source)      | 48MHz      |
      | Peripheral Clock (USB) (GCLK0 as source)        | 48MHz      |

 1. Enable the **8MHz Internal Oscillator (OSC8M)**. 
 1. Enable the **GCLK Generator 1** selecting the **OSC8M** as its clock source. Set the divider as 8 to get **1MHz GCLK1** output. 
 1. Use the **GCLK1** as source to **Fractional Digital Phase Locked Loop (FDPLL)**. Modify the multiplication factor to generate **48MHz** output. 
 1. Open the Advanced Settings of **FDPLL** and enable the **Bypass DPLL Lock**. 
 1. Use the **FDPLL** as source clock for **GCLK0** which in turn will be fed to the **CPU** as **48MHz Main Clock**.  
 1. Open **Peripheral Clock Configuration**. Enable the Peripheral Clock for USB and select the source as **GCLK0** and close the window.     
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step47.png)   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step47a.png)   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step55.png)    

### SAM E54 Xplained Pro Board   

      Clock configuration demonstrated in screen captures:   
      | Clock Name                                      | Frequency  |
      |-------------------------------------------------|------------|
      | 8-48MHz Crystal Oscillator - XOSC1              | 12MHz      |
      | GCLK Generator 1 - GCLK1 (XOSC1 as source)      | 1MHz       |
      | Fractional DPLL 0 - FDPLL0 (GCLK1 as reference) | 120MHz     |
      | Fractional DPLL 1 - FDPLL1 (GCLK1 as reference) | 96MHz      |
      | GCLK Generator 0 - GCLK0 (FDPLL0 as source)     | 120MHz     |
      | GCLK Generator 2 - GCLK2 (FDPLL1 as source)     | 48MHz      |
      | Peripheral Clock (USB) (GCLK2 as source)        | 48MHz      |
   
 1. **SAM E54 Xplained Pro Board** has a External **12MHz** Crystal mounted that will be used as reference clock. Enable **8-48MHz Crystal Oscillator** and set the enter the frequency as **12MHZ**. Select **CRYSTAL** in the drop down menu. It can be seen that **XOSCx (XOSC CTRL 1)** output will be **12MHz**.
 1. Enable **GCLK1**, select **XOSC1** as source and set divider value to **12**. Output of **GCLK1** will be **1MHz**.
 1. Enable **FDPLL0**, select **GCLK1** as it reference. Enter the multiplication factor as **119** to generate **120MHz** clock out. Alternately, clicking **Auto Calculate** will open the below dialog where desired frequency can be entered and the multiplication factor needed would be auto populated. 
 1. Enable **FDPLL1**, select **GCLK1** as it reference. Enter the multiplication factor as **95** to generate **96MHz** clock out. Alternately, clicking **Auto Calculate** will open the below dialog where desired frequency can be entered and the multiplication factor needed would be auto populated.
 1. Open the Advanced Settings of **FDPLL0/FDPLL1** and enable the **Bypass DPLL Lock**.
 1. Use the FDPLL0 as source clock for GCLK0 which in turn will be fed to the CPU as **120MHz** Main Clock.
 1. Use the FDPLL1 as source clock for GCLK2 with a clock divider 2 to generate **48MHz** clock which in turn will be fed to the USB through **Peripheral Clock Configuration**.
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step49.png)
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50.png)
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50a.png)
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50b.png)      
 **Note:** The user has to ensure that minumum/maximum ranges of reference/output clocks are maintained. Error message will be shown in **Red** colour if any of the frequency conditions are not met.    
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50c.png)   
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step50d.png)      

## Adding USB Device Components

Go to **Available Components -> Library -> USB -> Device Stack** and double click **CDC Function Driver**. This adds all the dependency components to the **Project Graph**. If the project is not going to use **FreeRTOS**, it need not be added.      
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
 **Note:** The endpoint numbers that appear by default may vary depending on the device family used. This is because, in certain devices, one endpoint address is capable of handling both IN and OUT transfers, other are not.      

 1. **Configuring USB Device Layer:**     
 Select **USB Device Layer** and depending upon the number of function drivers selected the field **Number of Functions** will be auto populated. Check the box next to **Enable SOF Events** for the application to get the notification for all SOFs. Select **cdc_com_port_single_demo** from the drop down box next to **Product ID Selection**. All other parameters can be left to their default values.    
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step37.png)    

 1. **Configuring USB Controller Driver:**      
 Select **USB High Speed Driver** and the relevant configurations will be visible in the **Configuration Options** window. Select the desired speed of operation from the drop down box next to **USB Speed Selection**. In this case we would select **High Speed**. VBUS Sense needs to be enabled manually through GPIO pin. The API to periodically check for VBUS status will be added by checking **Enable VBUS Sense**. By default, the name of GPIO pin will be **USB_VBUS_SENSE**.         
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/new_project_step38.png)    
 **Note:** For a custom board, the user is free to choose any GPIO as USB_VBUS_SENSE. The user has to configure that pin as GPIO IN with Pull-down enabled.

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

# Creating a USB CDC Device Application (app.c & app.h)      

A basic USB CDC Device project is ready with empty application file. Follow these steps to create a USB CDC Device application.    

The below files implement a complete USB Device CDC application. The **app.c** and **app.h** files generated by MHC can be readily replaced by these files.

   * [app.c](files/app.c)
   * [app.h](files/app.h)

# Running the Demonstration      
 This demonstration creates a USB device that enumerates as a serial (COM) port on the host (PC). Do the following to run this demonstration:      
 1. First compile and program the target device. While compiling, select the appropriate MPLAB X IDE project based on the demonstration board.     
 1. Attach the device to the host. If the host is a personal computer and this is the first time you have plugged this device into the computer, you may be prompted for a .inf file.     
 ![Microchip Technology](images/Create-your-first-usb-device-cdc-single-application/found_new_hardware.png)    
 1. Select the **Install from a list or specific location (Advanced)** option. Specify the <install-dir>/usb/apps/device/cdc_com_port_single/inf directory.    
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