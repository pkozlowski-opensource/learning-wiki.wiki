## Launching from the command line
* Use `Tools -> Create command line launcher` from the IDE to generate a shortcut (`wstorm` by default)

## Keyboard stop responding on Linux
* `export XMODIFIERS=""` in `webstorm.sh`: https://www.dropbox.com/s/8vl5wg6i2dg2mbn/webstorm.sh.fixed.txt?dl=0

## Configuration
### Livetemplates
* `~/Library/Preferences/WebStorm8/templates` on OSX 
* `~/.WebStorm7/config/templates` on Linux

### Plugins

#### Alt+8
* `^(.*?)\.js$` => `$1Spec.js`
* `^(.*?)Spec\.js` => `$1.js`
* `^(.*?)\.js$` => `$1.spec.js`
* `^(.*?)\.spec\.js$` => `$1.js`

