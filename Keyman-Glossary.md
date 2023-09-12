
### Context
The existing text in the document that immediately preceeds the insertion point. The context, particularly the last character of the context, can impact what text will be produced by the next keystroke. 

For example, a user is editing a document containing the text "abc123", and the user has clicked between the letters b and c so that the insertion point is after the second character in the document. The context in this scenario would be simply "ab".

### Client Application
The application that is receiving and applying the text input. The application could be a word processor or a browser or the system settings app -- any application that supports text input. 

### Deadkey
(Or **Dead Key**, shorthand **dk**) On a keyboard, a key that does not produce text output on its own but impacts the text produced by the next keystroke. 

For example, if the apostrophe key is defined as a dead key, then typing the apostrophe followed by the letter e, could produce the output é.

In Keyman keyboard language, the `deadkey` statement represents a [marker](#marker), and is Keyman's implementation for supporting deadkeys.

See [Marker](#marker)

### Input Method
A software component that is invoked by the operating system to support text input. An input method may support a single language and a single script, or it may support many scripts and languages with a single input method as Keyman does.

### Key Code
(Or **Virtual Key Code**) The value used by the operating system to identify the physical key that was pressed. 

For example, Microsoft Windows identifies the S key with key code 0x53 and macOS identifies the S key with key code 0x01.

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
See also [Deadkey](#deadkey).

A positional token in cached context and which is output from keyboard rules, that stores transient state, but which is not emitted as a character to the document. In the cached context, markers are conceptually stored between characters. Multiple markers can be inserted between a character pair, and those markers are ordered as well.

### Predictive Text
A keyboard feature that attempts to predict what words the user is typing, offering suggestions as the user types and also corrections in case the user has misspelled a word. To implement predictive text for a given language, a [lexical model](#lexical-model) is required. 

### Virtual Key Code
See [Key Code](#key-code)
