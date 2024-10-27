# Modules

Modules are additional functionalities for the TeamServer and the Beacon.
They are part of 3 world:
* Linux library .so for the TeamServer that are loaded by the TeamServer at start or upon instrution of reloading. 
* Linux library .so for the Beacon that are loaded by the Beacon when send with the loadModule instruction. When compiled to this end they doesn't contain any static strings, and only the necessary functions.
* Windows library .dll for the Breacon that are loaded by the Beacon when send with the loadModule instruction. When compiled to this end they doesn't contain any static strings, and only the necessary functions.

To this end modules are identified by Name TeamServer side and by hash Beacon side. In the same fashion error are represented by integer Beacon side and the translation is done TeamServer side.

```
virtual int init(std::vector<std::string>& splitedCmd, C2Message& c2Message) = 0;
virtual int process(C2Message& c2Message, C2Message& c2RetMessage) = 0;
virtual int followUp(const C2Message &c2RetMessage) {return 0;};
virtual int errorCodeToMsg(const C2Message &c2RetMessage, std::string& errorMsg) {return 0;};
virtual int recurringExec (C2Message& c2RetMessage) {return 0;};
```

## init

Executed TeamServer side and prepare the message send to the beacon. It can contain strings that are not embedded in the module send to the beacon when compiled in release mode

## process

Executed in Beacon side. Result is store in RetMessage. It doesn't contain any static strings, if an error occur it fill the errorCode of C2Message.

## followUp

Executed TeamServer side in case their is some action to be taken after the execution of the module. For exemple in the case of download, the followUp is in charge of saving the file into disk.

## errorCodeToMsg

Executed TeamServer side, translate any error code into the associated message to be send to the client.

## recurringExec

Exectued Beacon side in case their is a recuring action to be taken. For exemple the KeyLogger send any additional key pressed to the TeamServer each time their is a new communication made from the Beacon to the TeamServer.