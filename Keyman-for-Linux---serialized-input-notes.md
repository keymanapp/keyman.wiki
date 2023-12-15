```
title Keyman for Linux serialized input

# sequencediagram.org
User->ibus:[A]
activate ibus
ibus->keyman:[A]
activate keyman
deactivate ibus
keyman->(4)ibus:[A+]
deactivate keyman
activate ibus
ibus->(1)keyman:[A+]
activate keyman
deactivate ibus
keyman->(1)app:"a"
deactivate keyman

space -16

User->ibus:[B]
activate ibus
ibus->keyman:[B]
deactivate ibus
activate keyman

keyman->(4)ibus:[B+]
deactivate keyman
activate ibus
ibus->(1)keyman:[B+]
activate keyman
deactivate ibus
keyman->(1)app:"b"
deactivate keyman

space 20

```

![Untitled](https://github.com/keymanapp/keyman/assets/181336/250f0c7e-5c41-40b4-9dbc-db53a5406f1a)
