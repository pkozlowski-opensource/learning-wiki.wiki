## Command and their arguments
* `npm init` - interactively creates a new package.json file
* `npm install [package name] --save-dev` / `npm i [package name] -D` - add (dev) dependency on a new package and install this package

## Settings, cache etc.
* global modules installation paths:
  * Win: `C:\Users\[user name]\AppData\Roaming\npm\node_modules\[module name]`
  * OSX: `/usr/local/lib/node_modules/[module name]`; binaries linking to this folder from `/usr/local/bin/[module name]`