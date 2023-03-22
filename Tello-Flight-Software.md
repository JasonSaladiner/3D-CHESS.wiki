Tello Flight Software (TFS) is an extension of the djitellopy class. TFS adds additional capabilities such as location services, command recording, facial recognition, manual control, and threading of these capabilities. 

## Initialization
TFS is initialized with the static IP of the drone and any configuration options as **kwargs.  
Current configs are: (config=default value)
* logs = False
* location = True
* map = True
* showmap = True
* emControl = True
* manControl = False
### logs
Logs are the logging outputs of the djitellopy class. The default value of False only outputs warning logs or higher. If logs is True, then all logs will be output to console.
### location
Location will turn on or off the location thread. The location thread will update the TFS.position variable using both weighted sum of a running command vector and integration of the IMU. Location is a prerequisite of the map. 
### Map
map and showmap are used to determine the state of the mapping thread. If map is True, then the mapping thread will be started. If the showmap is True than the map will be displayed. If showmap is False then the map will run but will not show.  
_Note: map is a prerequisite of showmap_
### emControl/manControl
The emControl and manControl configurations represent the options for operator controls of the drones. emControl is the emergency control setting. The only controls are land and motor stop. manControl is manual control and contains WASD and Arrow key control.  
These control configurations are mutually exclusive. If both are True, emControl is given priority.  
_It is recommened that one of these be enabled. Otherwise the drone will execute its code with **no capability to stop**!_
