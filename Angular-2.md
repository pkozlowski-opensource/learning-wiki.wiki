## Node env update
* https://github.com/creationix/nvm
* `nvm install 4.1.1 && nvm alias default 4.1.1 && nvm use 4.1.1 && npm install -g npm@2.14.5`

## Dart env update
* `brew update`
* `brew upgrade dart dartium --devel`
* `pub cache repair`
* `pub get`

## Common pitfalls
* OOM errors during build: `node --max-old-space-size=2000 ./node_modules/.bin/gulp [task name]`

References:
* https://github.com/dart-lang/homebrew-dart
* https://www.dartlang.org/tools/pub/cmd/pub-cache.html