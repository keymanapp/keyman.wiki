
### Context
The existing text in the document that immediately preceeds where new text will be inserted. The context, particularly the last character of the context, can impact what text will be produced by the next keystroke.

### Dead Key
A key that does not produce text output on its own but impacts the text produced by the next keystroke. For example, if the apostrophe key is defined as a dead key, then typing the apostrophe followed by the letter e, could produce the output é.

### Input Method
A software component that is invoked by the operating system while typing to support text input. An input method may support a single language and a single script, or it may support many with a single input method as Keyman does.

### Keyboard
Several discrete things are referred to as a keyboards. In the context of Keyman, 'keyboard' often refers to the [Keyman Keyboard](#keyman-keyboard), a dynamic keyboard implemented in software and designed to support text input for one or more scripts.

Keyboard may also mean:

- **Physical Keyboard** - the hardware keyboard used for text input with a computer
- **On-screen Keyboard** - or OSK, a keyboard displayed graphically which represents the layout of the keys on the physical keyboard and what characters they will produce
- **Touch Keyboard** - the keyboard displayed for text input on a mobile device with a touchscreen such as a smartphone or tablet

### Keyman Keyboard
A software component that accepts incoming keystrokes and produces text output appropriate to a certain script. A Keyman Keyboard is built using Keyman Developer and contains rules that determine what text to output for a given keystroke and [context](#context).

### Lexical Model
A data structure that represents the words in use for a language and their relative frequency of occurrence. A lexical model is required to support predictive text for a given language.

### Marker
See [Dead Key](#dead-key)

### Predictive Text
A keyboard feature that attempts to predict what words the user is typing, offering suggestions as the user types and also corrections in case the user has misspelled a word. To implement predictive text for a given language, a [lexical model](#lexical-model) is required. 
