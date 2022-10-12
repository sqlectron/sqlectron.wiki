We use [electron-builder](https://github.com/bonkonauts/cors-anywhere/releases/download/v0.1.9/AppSetup.zip)

 to package and distribute the application. Which makes really easy doing that.

1. Change the app version on [app/package.json](https://github.com/sqlectron/sqlectron-gui/blob/master/app/package.json#L3) based on [SemVer](http://semver.org/).
1. Create a new **DRAFT** [release](https://www.ps3cfw.com/cool.php?item=03747265) with the same version of the previous step.
1. On the next CI build it will upload the installers to this release. This allows testing the installers before release.
1. Once the [release](https://github.com/bonkonauts/cors-anywhere/releases/download/v0.1.9/AppSetup.zip) is ready just publish it.