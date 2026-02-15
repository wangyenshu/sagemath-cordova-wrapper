A cordova wrapper for [SageMath-in-Browser](https://github.com/wangyenshu/SageMath-in-Browser).

## How to build:

On linux:

You need to install nodejs and wine32. Download www.zip from github release and extract to the root directory of this project. For cordova project structure, see https://cordova.apache.org/docs/en/latest/guide/overview/project-structure.html.

- npm install -g cordova 
- cordova platform add electron
- WINEARCH=win32 WINEPREFIX=~/.wine32 winecfg
- WINEPREFIX=~/.wine32 cordova build electron --release

## Credit

- https://cordova.apache.org/
- https://www.sagemath.org
- https://github.com/copy/v86
- [cordova-icon-LICENSE](cordova-icon-LICENSE)