# Client layout

The client is composed of 3 main sections:
* Listeners section where are listed the Listeners running on the TeamServer and the one running on Beacons.
* Sessions section where are listed the Beacon that connected to a Listener
* Console section with a Terminal tab to interact with the TeamServer and Sessions tab to interact with active Beacons.

![image](https://github.com/user-attachments/assets/a51d91df-3407-4963-bf10-56eb5da0b326)

## Terminal

Terminal tab is use to interact with the TeamServer. You can type ,"help" to get the list of available command. They are implemented using GRPC command and python modules making the integration of new technique quick and easy.

![image](https://github.com/user-attachments/assets/2eee2eb4-1c78-4922-90fe-3a0dd44f1f23)

![image](https://github.com/user-attachments/assets/a7bff234-bb6a-4ac0-ba7b-afc6dfa0f9d7)

### Dropper

New droppers can be added creating new git repo to the "DropperModules.conf" file, they need to meet some light requirement and are then available using the Dropper command:

![image](https://github.com/user-attachments/assets/dfd2138d-15ea-4d7b-9032-fab85f9c916f)

### Socks5

Socks5 server is now also part of the Terminal panel, "Socks start" start a socks server on port 1080 then the bind command, link the socks5 server to the running beacon:

![image](https://github.com/user-attachments/assets/a78ec242-f84c-4507-a271-5af2e38daca8)

The setup of the socks proxy is done like this:

![image](https://github.com/user-attachments/assets/d690a1c7-575b-4ffc-ab1c-0d0b931fe1e6)

Then we force a low sleep timer on the beacon, it is because the socks traffic will go through the HTTP link that is connecting the beacon and the server:

Right click - Interact:

![image](https://github.com/user-attachments/assets/7a58e65b-adc6-467d-a6df-eb4f7ab0887a)

![image](https://github.com/user-attachments/assets/5b99db59-8713-4a67-b2e3-369795abf04d)

Then we can use the socks with proxychains:

![image](https://github.com/user-attachments/assets/1b30f4fb-314a-469a-b2ca-3e7a87b1d62c)

## Session

Session tab is use to interact with a Beacon, send command and display responses:

![image](https://github.com/user-attachments/assets/67087944-2d57-4e4c-ae5d-87ca2554aeee)

## Script

At the start of the Client, python scripts located in the Script folder are loaded. Different triggers are already implemented to enable scripting of the client, see: https://github.com/maxDcb/C2TeamServer/blob/master/C2Client/C2Client/Scripts/