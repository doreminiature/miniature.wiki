Use `Miniature-development` branch for development and `master` when building.

* Install [Node](https://nodejs.org) and [Grunt](http://gruntjs.com).
* Download [Electron](https://github.com/electron/electron/releases).
* Clone 'https://github.com/doreminiature/miniature.git'
* Install development dependencies:`npm install`.
* Develop: `grunt dev`.
* Run browser: `/Path/To/Electron /Path/To/Miniature`.
* Build: `grunt windowsBuild`, `grunt macBuild`, `grunt linuxBuild`. Builds in `/Path/To/Miniature/dist`

If you are using OS X, install [Homebrew](http://brew.sh), then run `brew install fakeroot dpkg`.