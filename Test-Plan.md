Test Plan and Results

# Overall Test Plan

This test plan is designed to check the integration of the Raspbian Fork OS and also in the built
python gui script to make sure all of their packages work together and there are no functional
or graphical issues.

Test Case Descriptions

## Test 1 **Bootup Overlay**
* This test is to show that the correct boot image is loaded 
* Inputs: Power the Device 
* Outputs: The Autoconnect logo should be displayed with an accompanying progress bar. 
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 2 **Bootup Time** 
* This test is to show the speed at which the OS boots 
* Inputs: Power the Device 
* Outputs: The OS should be booted and displaying the App Home Screen within 30
seconds of power on.
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 3 **Settings App** 
* This test is to show correct operation of the settings App 
* Inputs: Select the settings app from the Main Menu 
* Outputs: The OS should switch to a settings menu with options for the user to change 
* Normal 
* Blackbox 
* Functional 
* Unit Test 


## Test 4 **Light Mode** 
* This test is to show that the OS can switch between light and dark mode 
* Inputs: Select the Settings Menu -> Toggle Light Mode switch 
* Outputs: The gui colors should switch between a light and a dark mode 
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 5 **TunerStudioMS App** 
* This test is to show correct operation of the TunerStudioMS App 
* Inputs: Select the EFI Analytics app from the Main Menu 
* Outputs: The OS should use java to launch the TunerStudioMS App and it should come on 
fullscreen.
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 6 **MegaLogViewer App** 
* This test is to show correct operation of the MegaLogViewer App 
* Inputs: Select the MegaLogViewer app from the Main Menu 
* Outputs: The OS should use java to launch the MegaLogViewer App and it should come 
on fullscreen.
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 7 **Audio Connection App** 
* This test is to show correct operation of the Audio Connection App \
* Inputs: Select the Audio Connection app from the Main Menu \
* Outputs: The OS should launch the AudioConnection App and it should come on \
fullscreen.
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 8 **Android Auto App** 
* This test is to show correct operation of the Android Auto App 
* Inputs: Select the Android Auto app from the Main Menu 
* Outputs: The OS should launch the Android Auto App and it should come on fullscreen. 
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 9 **Android Auto Device Connection** 
* This test is to show that android auto detects when a device is connected. 
* Inputs: Open the Android Auto App and Connect an Android Phone 
* Outputs: The phone should be connected and the app should respond 
* Normal 
* Blackbox 
* Functional 
* Unit Test 

## Test 10 **Android Auto Device Connection** 
* This test is to show that the Audio App detects when a device is connected. 
* Inputs: Open the Audio App and Connect a Phone 
* Outputs: The phone should be connected and the app should respond 
* Normal 
* Blackbox 
* Functional 
* Unit Test 


