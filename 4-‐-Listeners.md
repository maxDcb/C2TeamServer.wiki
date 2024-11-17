# TeamServer Listeners

Their is 4 types of listeners are available from the TeamServer: HTTP, HTTPS, TCP and DNS. They are started from the Listeners section of the client, by right clicking, "Add", "add Listener" then "OK":

![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/AddListener.png?raw=true)

![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/AddListenerTypes.png?raw=true)

![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/Listeners.png?raw=true)

Those listener once started wait to receive Beacon traffic. They can handle multiple Beacon connections.

# Beacon listeners

Beacon can also host listener of 2 types SMB and TCP. They are started using the "listener" command in the session section. Using this feature a chain of Beacon can be created:

![image](https://github.com/user-attachments/assets/52935dba-4225-4ae1-9475-b09712e75e81)

![image](https://github.com/user-attachments/assets/03171698-cc36-4b39-805f-e99a928b4157)

All the traffic is forwarded through the chain, even sock5 traffic. The chain can be composed of Linux and Windows links.
