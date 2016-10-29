Chen Meihan, Lanxiang Wang, Dickinson, Kelly S. Cheng, Xianqi

1.project objective  and what you expect to see.
The objective for this project is to connect the Raspberry Pi to the internet wirelessly. We expect the Raspberry Pi to be able to connect to the internet so we can find out information in the future.

2.We need to set up serial USB cable
MacOS X 10.9 to 10.11 https://www.adafruit.com/product/954
Search for terminal and type screen /dev/cu.
Raspberry pi log in. 
Type cd /etc/wpa_supplicant/
Need ssid and password


3. setup procedure
To set up for this project, we must first have the Raspeberry Pi ready to be connected to your computer at a later time. You will need to know the IP Address that you’re trying to connect to, so it would be ideal to have that information ready. After, you need to open the terminal window. You need to be able to see the file, so you enter in “cd /etc/wpa_supplicant/” and then you need to create a hashkey for tusecurewireless. 

4. summary and FAQ
Open another terminal window and use Grass color to differentiate the windows. Then type “sudo nano” and hit enter. After the information pops up, you need to create the new hash. Type echo –n and then whatever password you want to use. And then | iconv –t UTF-16LE |openssl md4 and then hit enter to generate the hash. Copy this into the configuration file and delete the old hash and paste. Change the identity to your TU ID name. Then save and type under the Save bar “sudo reboot.” If the password and identity are correct, the raspberry Pi will get its own IP Address. 
