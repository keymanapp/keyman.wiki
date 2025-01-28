
## Testing keyboards for Web and Mobile targets in Keyman Developer

From the .kmn tab --> Build --> <kbd>Test Keyboard on web</kbd> --> <kbd>Open in browser</kbd>


## Testing package installer for installing kmp

From the .kps tab --> Build --> <kbd>Test package on web</kbd> --> <kbd>Open in browser</kbd>

## Clearing the keyboard list in the dropdown
From the file browser:
Navigate to `[user]/AppData/Roaming/Keyman/Keyman Developer/Server`
--> rm `cache/` and `cache.json`

## Restarting Keyman Developer server
```bash
cd /c/Program Files (x86)/Keyman/Keyman Developer
node server
```
