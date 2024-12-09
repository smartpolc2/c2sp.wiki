# Solution overview

The developed solution consists of an detachable IoT platform for pollution monitoring that can be installed on an USV or simple boat. In case of USV existence, a remote control system will be used for real time remote controlling. A C2 application shall be used in both cases for mission planning and mission monitoring. Mission monitoring means visualizing platform status, including alerting and status of data acquisition. The communication infrastructure makes of long range radio communication, including Lora technology. The data is collected at the shore control center (SCC) for offline pollution data analysis.

# Physical architecture
![image](https://github.com/user-attachments/assets/ca292604-849b-498e-9a15-914cd4d916bc)
The above diagram shows the physical elements of the solution that allow its function with or without the existence of the USV. In both cases, pollution DAQ is mandatory and collection of data to SCC.
![image](https://github.com/user-attachments/assets/24642f7b-7a61-4fc2-af24-cf257f07114c)
![image](https://github.com/user-attachments/assets/22586a20-fa9d-4445-9ee8-8201be5e7384)
The SCC contains:
-	General computer + The C2 Application *)
-	Remote control device
*) The C2 application also contains a Lora based backup navigation feature.

The mobile platform contains:
-	The USV (if the case) – responsible with displacement to the designated monitoring pollution area
-	The IoT platform – responsible with pollution data acquisition
-	Between the mobile platform and SCC there is a direct network communication infrastructure based on Lora technology





