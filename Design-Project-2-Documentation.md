## Installing OS on micro sd card
1. Get your micro sd card, micro sd carb reader/writer, and windows 10 computer
2. Insert the micro sd card into the micro sd card reader/writer
3. Plug the male USB type A end of the micro sd card reader/writer into the female USB type A port in your computer
4. On your computer go to the following url: https://downloads.raspberrypi.org/imager/imager_1.4.exe
5. When a pop up box appears click on the Save File button

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/saveFileImager.PNG)

6. Open File Explorer 

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/fileExplorer.PNG)

7. In File Explorer in the left column under This PC click on Downloads

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/downloads2.PNG)

7. In the right column double click on the file named imager_1.4

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/downloads.PNG)

8. A User Account Control pop up will appear. Click Yes on this pop up

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/userAccountControl.jpg)

9. Raspberry Pi Imager Setup will then open

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/PiImager1.PNG)

10. Click on the Install button and then wait
11. When Raspberry Pi Imager is finished installing you will see the following

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/PiImager2.PNG)

12. Click on the button that says Finish
13. On the bottom of your screen you will see the following icon

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/piImagerIcon.PNG)

14. Click on the icon to open Raspberry Pi Imager
15. Next Click on the button that says CHOOSE OS 

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/piImager.PNG)

16. Select the second option, Raspberry Pi OS (other)

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/os1.PNG)

17. Then select Raspberry Pi OS Lite (32-bit)

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/os2.PNG)

18. Click on the button that says CHOOSE SD CARD

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/piImager.PNG)

19. Select your sd card from the list

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/pickSD.PNG)

20. Click on the button that says WRITE

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/write.PNG)

21. A Warning pop up will appear. Click the button that says YES

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/deletedata.PNG)

22. When the OS is successfully written to your sd card you will see the following

    ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/done.PNG)

23. Click the button that says CONTINUE
24. Click on the X in the top right corner of Raspberry Pi Imager

## Setup OS on Raspberry pi
1. Take the micro sd card and insert it into the micro sd card slot on the raspberry pi
2. Take your micro usb cable to usb female cable and plug the micro usb male connector into the micro usb female connector on the raspberry pi that says PWR IN above it
3. Plug your usb wall charger into an outlet
4. Plug the usb male connector on the micro usb to usb male cable into the female usb connector on the usb wall charger
5. Get your hdmi male to hdmi female cable and monitor/tv
6. Connect the hdmi male connector into the hdmi female connector on the monitor/tv
7. Connect the hdmi male connector into the hdmi female connector on the raspberry pi
8. Power on the monitor/tv
9. Get your usb keyboard and connect its usb male connector into a usb female connector on the raspberry pi
10. Wait until you see a login prompt on the monitor
11. Enter the default credentials for raspbian OS (username: pi, Password: raspberry)

#### Create new user
1. To create a new user type in the following command change 'username' to the username you want to use            
   `sudo useradd username`
   
   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/adduser1.PNG)

2. Next enter the password that you want to use with the new user
3. You will then be prompted to enter the password again
4. Next you will be asked for Full Name, Room Number, Work Phone, Home Phone, Other. Press Enter on each one of these to enter nothing

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/adduser2.PNG)

5. Then you will be asked if the information is correct. Enter Y and then press Enter
6. You have finished creating your new user

#### Delete pi user
1. First you will need to reboot the raspberry pi. Use the following command            
   `sudo reboot`
2. Wait for the system to finish booting and login using your new user credentials
3. To delete the pi user enter the following command          
   `sudo deluser pi`
4. You will be prompted to enter your users password
5. Pi user has now been deleted

#### Connect raspberry pi to the internet
1. Enter the following command to open the raspberry pi configuration tool        
   `sudo raspi-config`
2. Enter your password when prompted to do so
3. Your screen should show the following

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network1.PNG)

4. Hit the down arrow key and then press enter. This will take you to the Network Options

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network2.PNG)

5. Hit the down arrow key and then press enter. This will take you to setup a Wireless LAN connection
6. When it says "Please enter SSID" enter the name of the network that you wish to connect to then press enter

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network3.PNG)

7. Next enter the password to the network that you wish to connect to and press enter

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network4.PNG)
8. You have successfully connected your raspberry pi to the internet

#### Change the hostname 
1. Enter the following command to open the raspberry pi configuration tool        
   `sudo raspi-config`
2. Enter your password when prompted to do so
3. Your screen should show the following

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network1.PNG)

4. Hit the down arrow key and then press enter. This will take you to the Network Options

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network2.PNG)

5. Click enter to enter Hostname setup
6. You will get the following prompt. Click enter on <ok>

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/hostname.PNG)

7. When you see "Please enter a hostname" type in Capstone then press enter

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/hostname2.PNG)

8. You have successfully changed the hostname of the raspberry pi

#### Enable ssh
1. Enter the following command to open the raspberry pi configuration tool        
   `sudo raspi-config`
2. Enter your password when prompted to do so
3. Your screen should show the following

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/network1.PNG)

4. Click the down arrow key four time and press enter. This will take you to the Interfacing Options

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/ssh1.PNG)

5. Click the down arrow key once and press enter. This will take you to the SSH configuration
6. When you see the following press the left arrow key and click enter. This will enable ssh

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/ssh2.PNG)

7. The following will appear. Click enter

   ![](https://github.com/RichardSwierk/Champlain-Capstone/blob/master/design%202/ssh3.PNG)

8. You have successfully enabled ssh on the raspberry pi

## Install software

usbmon = tool used to get data being sent over usb              
python = the language the code for this project will be written in                                   
pip = used to install python packages                  
usbmon-tools = python package to make interfacing with usbmon easier         

#### usbmon
1. Use the following command to load usbmon:
   `sudo modprobe usbmon`
2. mount debugfs to /sys/kernel/debug:
   `sudo mount -t debugfs none_debugs /sys/kernel/debug`

#### python
1.Install python with the following command:
   `sudo apt-get install python -y`

#### pip
1. Install pip with the following command:
   `sudo apt-get install python3-pip python-pip -y`

#### usbmon-tools
1. Install usbmon-tools python package with the following command:
   `sudo python3 -m pip install usbmon-tools`

