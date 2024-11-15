# Client layout

The client is composed of 3 main sections:
* Listeners section where are listed the Listeners running on the TeamServer and the one running on Beacons.
* Sessions section where are listed the Beacon that connected to a Listener
* Console section with a Terminal tab to interact with the TeamServer and Sessions tab to interact with active Beacons.

![image](https://github.com/user-attachments/assets/a51d91df-3407-4963-bf10-56eb5da0b326)

## Terminal

Terminal tab is use to interact with the TeamServer. Currently, there are 3 commands available. They are implemented using GRPC command and python modules making the integration of new technique quick and easy.

![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/GenerateDropper.png?raw=true)  

| Mehode           | Description      |
| :--------------- | :--------------- |
| Host             | Upload a file on the teamserver to be downloaded by a web request from a web listener (http/https). |
| Generate         | Mode available: <br>WindowsExecutable generate 2 droppers, an EXE and a DLL from the appropriate beacon link to the given listener.<br>GoWindowsExecutable, generate 3 modules dropper compiled with go, one EXE, one DLL and one SVC from the appropriate beacon link to the given listener |
| GenerateAndHost  | Mode available: <br>PowershellWebDelivery generate a payload that is store on the teamserver to be downloaded by a web request from a web listener (http/https), and the one-liner in powershell to deliver the payload. |

## Session

Session tab is use to interact with a Beacon, send command and display responses:

![image](https://github.com/user-attachments/assets/67087944-2d57-4e4c-ae5d-87ca2554aeee)

