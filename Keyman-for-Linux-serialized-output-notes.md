```
title Serialized output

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

![KeymanForLinuxSerializedOutput](https://github.com/keymanapp/keyman/assets/181336/76b34c6f-fb12-42bd-9041-b79c3b5809a5)

