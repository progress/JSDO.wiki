The following steps show how to build npm packages for the JSDO from the develop branch:

1. git clone https://github.com/progress/JSDO.git
1. cd JSDO
1. git checkout develop
1. npm install
1. npm run build:jsdo
1. npm run build:jsdo-core
1. npm run pack:jsdo-core
1. cd packages\ng-datasource
1. npm install ....\build\packages\progress-jsdo-core-7.0.0.tgz
1. npm install
1. npm install @angular/core@8.0.0
1. npm install rxjs@6.5.3
1. npm install zone.js@~0.9.1
1. npm install @types/node@8
1. npm run build:ds
1. npm run build:jsdo-angular
1. npm run pack:jsdo-angular

Once you have build the packages for jsdo-core and jsdo-angular, then you can install the packages in your own projects by referring to the .tgz files:
* npm install <path>\JSDO\build\packages\progress-jsdo-core-7.0.0.tgz
* npm install <path>\JSDO\packages\ng-datasource\build\packages\progress-jsdo-angular-7.0.0.tgz
