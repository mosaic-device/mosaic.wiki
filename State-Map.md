# State Maps

This page shows the devices states and what moves it between them. The diagram shows every state at once and the table below will give each states details. Input columns will be filled in on [[Input Contract]]. The pairing protocol behind the Setup states is in [[Device Connection and Pairing Flow]] (#57).

```mermaid
stateDiagram-v2
    [*] --> Boot

    Boot --> Setup : not paired
    Boot --> Operational : already paired

    state Setup {
        [*] --> WaitingForWiFi
        WaitingForWiFi --> JoiningWiFi : Wi-Fi details received
        JoiningWiFi --> ReachingServer : Wi-Fi online
        ReachingServer --> WaitingForPairing : code received
        ReachingServer --> ServerError : unreachable, bad URL or TLS failure
        ServerError --> ReachingServer : automatic retry
        ReachingServer --> UpdateRequired : version rejected
        WaitingForPairing --> WaitingForPairing : code expired, new code shown
        WaitingForPairing --> [*] : paired in admin app
    }
    note right of Setup
        Wi-Fi already saved: starts at JoiningWiFi.
        Unpaired from admin app: starts at ReachingServer.
    end note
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
            [*] --> Reconnecting
            Reconnecting --> Online : server accepts credential
            Online --> Reconnecting : Wi-Fi or connection lost
            Reconnecting --> Offline : retries failed
            Offline --> Reconnecting : automatic retry
        }
        --
        state FocusMode {
            [*] --> FocusOff
            FocusOff --> FocusOn : turn on
            FocusOn --> FocusOff : turn off
        }
    }
    note right of Operational
        Losing Wi-Fi or the server never changes the screen.
        Only the Connection track changes.
    end note

    Operational --> Setup : unpaired from admin app
```
