This page is a WIP

Occasionally, a new text editor will be released that has issues working with Keyman and other language input methods, specifically related to when a `backspace` key is pressed. 

Summary: 
The problem revolves around the handling of deletion of clusters vs. individual code points. Instead of deleting only the code point preceding the insertion point, some editors delete the entire cluster when the backspace key is pressed.

Example:
With left-to-right(LTR) language you have a keyboard key sequence that inserts combined code points such as “x” “y”, resulting in a cluster or grapheme “z”. The cursor is positioned to the right of the cluster z. When backspace key is pressed, the expected behaviour should be to delete the code point "y" while leaving "x" intact. However, some editors in recognising the cluster delete both code points on the single backspace key press.
See examples at the bottom of this page.

Why this is a problem? 
Keyman works as a rules-based input method: it maintains the context of what has been entered. If a certain codepoint sequence matches a rule then it will cause the correct number of codepoints already output to be deleted, using backspaces, and replaced by a new codepoint or sequence of codepoints. When the whole cluster and not a single character is deleted too many characters are removed before inserting the new characters. The end result to the user is that text is messed up.

In Windows, the standard behaviour with backspace is to delete a single codepoint. The decision of how much to delete with backspace is left to the input method. This behaviour is the norm in Windows edit and richedit controls, Microsoft applications, including Office and Edge, and the majority of third-party applications.

Keyman also supports the Text Services Framework, which is the Microsoft-recommended way to enable enhanced integration of text input services in your application. With this available the handling of deletion is still the same. 


Khmer Angkor example

* x + j = ខ្
* x + j + m = ខ្ម
* 1 backspace =ខ្
* 2 backspace =ខ
* 3 backspace = 

Devanagari example
TODO: Example is not complete I need to verify if there are multiple code points or a delection and new unicode character displayed.

a. क +  ् + क → क्क

b. क +  ् + त → क्त

In row typing 
क +  ् → क्

Need to verify without typing backspace does the keyman engine send out backspace and then insert a new code point. This is the example I am looking for just not sure I have it here. 

क् + क → क्क

क्क + backspace  → क्
Could then obtain row bs output by entering त
क् +  त → क्त
When the whole cluster is deleted by backspace you lose the whole cluster
क्क + backspace  → 
