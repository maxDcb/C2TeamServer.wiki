# Exploration C2 Framework

<p align="center">
<img src="https://github.com/maxDcb/C2TeamServer/blob/master/images/Exploration1.png?raw=true" />
</p>

## What it is

Exploration is a redteam Command and Control framework.  
This repository contains the TeamServer and the Client.  
The release includes the TeamServer the Client with preconfigured certificate as well as the beacons and modules for windows from [C2Implant](https://github.com/maxDcb/C2Implant).

```
wget -q $(wget -q -O - 'https://api.github.com/repos/maxDcb/C2TeamServer/releases/latest' | jq -r '.assets[] | select(.name=="Release.tar.gz").browser_download_url') -O ./C2TeamServer.tar.gz
mkdir C2TeamServer && tar xf C2TeamServer.tar.gz -C C2TeamServer --strip-components 1
```

## Introduction

The TeamServer is a stand alone application, coded in c++, that handle listeners. The client, coded in python, communicate with the TeamServer through GRPC.  
Beacons run on the victime host. Each Beacons which connects back to the TeamServer open a new session. This session is used to control the Beacon, send commands and receive results.  
Listener and Beacons can communicate through TCP, SMB, HTTP ,HTTPS and Github issues depending on the situation.


![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/ListenersAndSessions.png?raw=true)


![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/ListenersAndSessions2.png?raw=true)


A compiled version of the TeamServer is ready to use in the Releases, with some default certificats for GRPC communication and HTTP Listener:

## TeamServer 

The TeamServer binary is in Release/TeamServer  
it's launched using 

```
cd Release/TeamServer  
./TeamServer
```

![alt text](https://github.com/maxDcb/C2TeamServer/blob/master/images/TeamServerLaunch.png?raw=true)

## Client

The Python Client is installed with pipx using the following command:

```
pipx install git+https://github.com/maxDcb/C2TeamServer.git#subdirectory=C2Client 
```

The public key from the TeamServer is used by the client to authenticate to the TeamServer

```
export CA_CERT_PATH=/path/to/teamserver/cert/server.crt
c2client --ip 127.0.0.0 --port 50051 --dev
```
