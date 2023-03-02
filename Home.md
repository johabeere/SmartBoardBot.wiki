# Welcome to the SmartBoardBot wiki!
## First installation
_Please make sure you follow the instructions of mechanics and electronics first._  
With an up-to-date Raspberry Pi 3B+/4 and a network connection, run the following commands:
```
git clone https://github.com/johabeere/SmartBoardBot
cd ./SmartBoardBot/
sudo ./install.sh
```
## First access
- Open port `8080` of the Raspberry Pi on your local network (`http://"YOUR HOSTNAME OR IP ADDRESS":8080`)   
- Create new user account via "Admin Panel"    
&nbsp;&nbsp;&nbsp;Credentials:   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Username: admin   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Password: admin    
![Screenshot 2023-03-02 134945](https://user-images.githubusercontent.com/50925110/222433529-54e1e242-8f3f-40df-b6e6-c2f5ee3ad31b.png) 
- Log in with your user account
## Usage
- Open port `8080` of the Raspberry Pi on your local network (`http://"YOUR HOSTNAME OR IP ADDRESS":8080`)
- Log in with your user account
## Dashboard
This is where you start drawing jobs and monitor their progress.
### Start drawing process
1. Upload the SVG or JPEG file you want to draw
2. Enter the X and Y start coordinates
3. Set pixel scale and select pen
4. Select old compiler
5. Confirm drawing (press "Zeichnen!" button)  
_The board should now start the drawing process._
![Screenshot 2023-03-02 142625](https://user-images.githubusercontent.com/50925110/222441469-0f9a63d3-6292-4dc5-8bfd-fb43ff14784b.png)
### Start scanning process
This interface is not implemented yet.
## Connection
Debug information and status logs are accessible here. 
### Show connection
This interface indicates whether your connection is running or not.
### Connection Log
Through this interface you can view logs, apply filters to logs and send g-code manually.
![Screenshot 2023-03-02 133505](https://user-images.githubusercontent.com/50925110/222433209-7dc16d49-94bb-4eee-8fab-7d76adc6cc12.png)
### Connection Stats
Not implemented
## Files
Files that have been uploaded can be viewed here and theoretically recalled (the last part is not implemented yet).
### Show Uploads
Not implemented
### My Uploads
Here you can view a database of already uploaded files.
### Teacher Uploads
Not implemented
