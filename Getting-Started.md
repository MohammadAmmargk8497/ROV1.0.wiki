In this section we will discuss how to get the system up and running. As discussed earlier the code base is divided into two; the Base Station and the Vehicle. In order to start we first need to setup the USB over IP. This is how its done:  
## Setting USB over IP--->
### On the BS side(linux):

1. ```sudo apt-get install linux-tools-generic hwdata```

2. ```sudo modprobe usbip_host```

3. ```sudo nano /etc/modules```

4. add ```usbip_host``` to the end of texts. 
  
####End of First-Time Setup####

5. ```lsusb``` to see a list of attached USB devices

6. ```sudo usbip list -p -l```

7. ```sudo usbip bind --busid="Bus ID"``` enter busid from the above list command

8. ```sudo usbipd``` Start the Daemon

### On the Vehicle side(rpi):
0. On RaspberryPi before using Pip first do 
     ```sudo rm /usr/lib/python3.11/EXTERNALLY-MANAGED```. 

1. ```wget http://raspbian.mirror.net.in/raspbian/raspbian/pool/main/l/linux/usbip_2.0+5.10.158-2+rpi1_armhf.deb```  or ```sudo apt-get install linux-tools-generic hwdata ``` and skip 2 and 3.

2. ```make the folder executable using chmod +x Folder Name```

3. ```sudo apt install ./usbip_2.0+5.10.158-2+rpi1_armhf.deb```

4. ```sudo modprobe vhci-hcd```

5. ```sudo nano /etc/modules```

6. add ```vhci-hcd``` to the end of texts. 
  
####End of First-Time Setup####

7. ```sudo usbip attach -r "IP Address" -b "Bus ID"```

## Execute the Scripts  

### Vehicle Side (RPI) 

1. ```cd Desktop/ROV1.0``` and ```python Control.py```

2. ```python cam_vehicle.py```

### BS Side

1. ``` python joystickrender.py```

2. ``` python opencvserver.py```


