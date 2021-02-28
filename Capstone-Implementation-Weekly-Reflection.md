## Week of 2/1/2021
* Began to write program to pull data from the PCV (Power Commander V)
* Found that the PCV is seen as a HID device
* Found that in order for the PCV to start sending data it first needs to receive an alive command
* The project that I found that someone else did to pull data from a PCV no longer works
* The code for the PCV android app has to many dependencies, so I am trying to make my own code
* Issue that I can not really continuously test my code. I have to try an write all of the code without testing it
* Usually when I code I would write a piece of the code test it to make sure it work then wire the next and test it, but with this project my motorcycle is about a 5 minute walk away from me so I can not do that
* Spent about 3 hours trying to get the project I found that interfaces with the PCV to work and it needed dependencies that no longer existed
* Spent about 2.5 hours on coding and trying to find ways to send command to the PCV, still have not found a good way to send command to the PCV

## Week of 2/8/2021
* Started to try and find the commands, in the android app code, that are sent to the PCV to get information from it 2 hours
* Wrote more code for the program to pull data from the PCV 1.5 hours
* An issue was trying to find the information that I wanted in the code of the android app
* Trying to find programs on linux that I can use to send commands to the PCV

## Week of 2/15/2021
* Wrote code to get data from the PCV - 7 hours
* Found a python package that can be used to send packet to HID device
* Started to look at java code made by someone else to pull data from the PCV
* Started to write code to create packet to send to PCV based off other code I found
* Will need at least another week to be able to finish code

## Week of 2/22/2021
* Decided to write the code in java
* Started to write the coed using the code from the android app and from another project I found
* Ran into some issues with the java code I was referencing being outdated and had to find newer ways
* Spent a total of 5 hours on the code this week, will hopefully finish it by next week