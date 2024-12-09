# Architecture overview
Marine pollution monitoring is a continuous process. Taking into consideration the selected use cases, the designed system will follow the very basic procedure
![image](https://github.com/user-attachments/assets/3d2e7ae6-247d-4325-a4e3-3baf3027ccf1)
AI processing of open available satellite images will provide some initial trends and early warning signs for pollution accumulation. If thresholds are over fulfilled, local pollution monitoring could be applied (using the USV or some other boat displacement with the sensors equipment box loaded).

# Initial System Architecture
The very basic system architecture, as depicted from the initial objectives can be seen below.
![image](https://github.com/user-attachments/assets/095b308b-f9c7-446e-85ba-4c8938b3771f)

# Physical Architecture
![image](https://github.com/user-attachments/assets/988d41f6-0d3f-4298-a6ba-13ca64b06ed7)
In respect to the USV Pollution Monitoring subsystem there are several physical components that implements the needed functionalities:
* (mobile platform) GPS
* This equipment is part of the IoT platform and represents the reference GPS position for the collected pollution data
* (mobile platform) Sensors box
* This equipment is part of the IoT platform and represents the sensors and the data acquisition devices that collect the pollution data
* Engine & navigation subsystem
* This equipment is direct responsible with the execution of commands upon USV’s engine and propellers; also, this equipment collects that safety and status of floating USV platform
* This equipment is part of the floating platform (USV boat)
* (mobile platform) Video Equipment
* This equipment is a video camera for video streaming
* This equipment is installed on the floating platform (USV boat)
* (mobile platform) Serial Server
* This equipment is part of the IoT platform and implements the logic behaviour for DAQ, data transmission to shore and backup remote control capabilities
* (USV) Navigation controller
* This equipment implements the logic for engine management and navigation handling; the devices relates directly with the engine & navigation subsystem
* This equipment is part of the floating platform (USV boat)
* (mobile platform) LORA transceiver
* This equipment is part of data transmission and is installed on the mobile platform (USV or boat)
* (USV) Telemetry Equipment
* This equipment is part of USV
* (shore) Telemetry Equipment
* This equipment is part of USV remote control
* (shore) LORA transceiver
* This equipment is part of data transmission and is installed on the shore side (it represents the counter part of (mobile platform) LORA transceiver)
* (shore) Serial Server
* This equipment is installed on the shore side and implements the logic behaviour for remote requests for DAQ, data transmission and backup remote control capabilities (it represents the counter part of (mobile platform) Serial Server)
* (shore) C2 Equipments
* C2 computer
* Remote Control Device

# Workflow 1: Modular system
![image](https://github.com/user-attachments/assets/e82738d3-eec2-4fea-b99b-1df56ba494bc)
Due to user’s requirements the SmartPol solution will work at the same pollution monitoring performances in case of existing of an USV and also in case of not using an USV, but having instead a normal boat or manual instalment of the Iot platform. The IoT platform which is part of both configurations is designed to work the same, collecting and transmitting data to shore center.
The system’s architecture is designed such that the two subsystems will function independently, both of them having independent power sources. In case of USV the IoT platform will have a direct interface to the USV navigation (mobile platform Serial Server -  USV Navigation controller).

# Workflow 2: Dual Remote Control Capability
![image](https://github.com/user-attachments/assets/a2435396-74e1-4504-beec-452ab4af2b32)
Due to user’s requirements the SmartPol solution will work with dual remote control capability, in one case a full telemetry solution will be used (main) and as a backup (secondary) a remote control capability using Lora data communication infrastructure.
The system’s architecture is designed such that the two subsystems will function independently, both of them having independent power sources, processing power and specific software implementation.
Continuous update to the navigation stat
When the primary/main remote control capability is used, the Navigation Controller on the USV is fully responsible with sending commands and transmission of navigation status updates back to Remote Control.
When the secondary remote control capability is used the Navigation Controller is used as an interface from the mobile platform Serial Server, which is only forwarding the navigation commands received from the C2 App user interface. Updates to the C2 App user interface of the navigation status is done by updating the USV’s GPS position.






