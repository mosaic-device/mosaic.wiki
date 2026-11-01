# State Maps

This page shows the devices states and what moves it between them. The diagram shows every state at once and the table below will give each states details. Input columns will be filled in on [[Input Contract]]. The pairing protocol behind the Setup states is in [[Device Connection and Pairing Flow]] (#57).

## Diagram
```mermaid
stateDiagram-v2
    [*] --> Boot
 
    Boot --> Setup : not paired
    Boot --> Operational : already paired
 
    state Setup {
        [*] --> WaitingForWiFi
        WaitingForWiFi --> Connecting : Wi-Fi details received
        Connecting --> WaitingForPairing : connected
        WaitingForPairing --> [*] : paired in admin app
    }
    Setup --> Operational : setup complete
 
    state Operational {
        state Screens {
            state "Incoming notification" as Incoming
            state "Notification detail" as Detail
            [*] --> Home
            Home --> Settings : open settings
            Settings --> Home : back
            Home --> Incoming : notification arrives or is waiting [urgent OR focus mode off]
            Incoming --> Detail : View
            Incoming --> Home : Not now / timeout
            Detail --> Home : back
        }
        --
        state Connection {
            [*] --> Online
            Online --> Reconnecting : connection lost
            Reconnecting --> Online : reconnected
            Reconnecting --> Offline : retries failed
            Offline --> Reconnecting : retry
        }
        --
        state FocusMode {
            [*] --> FocusOff
            FocusOff --> FocusOn : turn on
            FocusOn --> FocusOff : turn off
        }
    }
 
    Operational --> Setup : unpaired from admin app
```
