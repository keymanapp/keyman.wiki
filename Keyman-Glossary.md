
### Context
The existing text in the document the immediately preceeds the position where new text will be inserted. The context, particularly the last character of the context, may impact what text will be produced for the next keystroke.

### Dead Key
A key that does not produce text output on its own but impacts the output produced by the following keystroke. For example, if the apostrophe key is defined as a dead key, then typing the apostrophe followed by the letter e, could produce the output é.

### Keyboard
Several discrete things are referred to as a keyboards. In the context of Keyman, 'keyboard' often refers to the [Keyman Keyboard](./Keyman-Glossary#keyman-keyboard), a dynamic keyboard implemented in software and designed to support text input for one or more scripts.

Keyboard may also mean:

- **Physical Keyboard** - the hardware keyboard used for text input with a computer
- **On-screen Keyboard** - or OSK, a keyboard displayed graphically which represents the layout of the keys on the physical keyboard and what characters they will produce
- **Touch Keyboard** - the keyboard displayed for text input on a mobile device with a [touchscreen](https://en.wikipedia.org/wiki/Touchscreen) such as a smartphone or tablet

### Keyman Keyboard
A software component that accepts incoming keystrokes and produces text output appropriate to a certain script. A Keyman Keyboard is built using Keyman Developer and contains rules that determine what text to output for a given keystroke and [context](#context).

### Marker
See [Dead Key](#dead-key)