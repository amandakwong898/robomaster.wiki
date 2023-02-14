# Gaining root access to the Robomaster S1 allows for more functionality, including access to the official SDK. Below are the steps we followed:

## **Requirements:**
### - Android SDK Platform‐Tools (https://developer.android.com/studio/releases/platform-tools)
### - Micro USB Cable
### - Latest Robomaster S1 App & Firmware
### - Windows 10 (preferred, although it should work for any OS)

## **Clone this repo:**
### git clone https://github.com/collabnix/robomaster

## **Steps:**
### 1. Unzip the Android SDK Platform‐Tools somewhere in your system (preferably on your Desktop to easy access)
### 2. Use the Intelligent Controller Micro USB Port and connect the S1 to your computer
### 3. Start the Robomaster S1 application. Go to the Lab, create a new Python application and paste the following code:

`def root_me(module):
__import__=random.__dict__['__builtins__']['__import__']
return __import__(module,globals(),locals(),[],0)
builtins=root_me('builtins')
subprocess=root_me('subprocess')`

### 4. Ensure that you run the Code within the S1 Lab. If you followed the steps correctly there should be no compilation errors. The console will show: Execution Complete
### 5. Ensure that you don’t close the S1 Application. Open an Explorer window and go to the directory which holds the earlier extracted Android Platform Tools. Open a PowerShell in this directory (Shift + Right‐Click)
### 6. Run the following ADP commands:

`.\adb.exe devices`
`.\adb.exe shell`

Source: https://collabnix.com/the-dji-robomaster-s1-bot-hacked/ (slightly modified/updated)
