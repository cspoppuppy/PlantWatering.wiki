## Install Python packages in Raspberry Pi

* Pip: "sudo apt-get install python3-pip"
* Raspberry Pi GPIO: "sudo apt-get install rpi.gpio"
* Python schedule: "sudo pip3 install schedule"

## Copy code and log file to raspberry pi (save them under the same directory)

* [WaterPump.py](https://github.com/cspoppuppy/PlantWatering/blob/master/WaterPump.py)
* [WaterPumpLog.csv](https://github.com/cspoppuppy/PlantWatering/blob/master/WaterPumpLog.csv)

## Test 

1. Put water pump in a bow of water
2. Go to the directory contains the code, run script using "sudo python3 WaterPump.py" 
3. Turn switch on and off, and the water should be pumped/stopped accordingly
4. Turn the switch off, and stop script running with Ctrl+C
5. Amend the scheduled time by "sudo nano WaterPump.py", find the line of code:

   `schedule.every().day.at("09:00").do(ScheduledPump)`
   
   Change "09:00" to one or two minutes later than your current time
   
   Save the change with Ctrl X -> Y -> Enter
6. Re-run the script with "sudo python3 WaterPump.py", wait to see the water pump works
7. If all work fine, amend the schedule as you desired for your beloved plant, and save the change

## Start WaterPump.py when Pi starts
* Edit local file: "sudo nano /etc/rc.local"
* Before "exit 0" at the end, add "sudo python3 [your directory]/WaterPump.py &"
* Reboot pi: "sudo reboot"


