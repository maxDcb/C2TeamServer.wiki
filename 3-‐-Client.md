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

New droppers can be added creating new git repo to the "DropperModules.conf" file, they need to meet some light requirement and are then available using the Dropper command:

![image](https://github.com/user-attachments/assets/dfd2138d-15ea-4d7b-9032-fab85f9c916f)

Socks5 server is now also part of the Terminal panel, "Socks start" start a socks server on port 1080 then the bind command, link the socks5 server to the running beacon:

![image](https://github.com/user-attachments/assets/a78ec242-f84c-4507-a271-5af2e38daca8)



## Session

Session tab is use to interact with a Beacon, send command and display responses:

![image](https://github.com/user-attachments/assets/67087944-2d57-4e4c-ae5d-87ca2554aeee)

