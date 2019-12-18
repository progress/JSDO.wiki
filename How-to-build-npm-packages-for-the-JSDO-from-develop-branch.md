The following steps show how to build npm packages for the JSDO from the develop branch:

git clone https://github.com/progress/JSDO.git
cd JSDO
git checkout develop
npm install
npm run build:jsdo
npm run build:jsdo-core
npm run pack:jsdo-core
cd packages\ng-datasource
npm install ....\build\packages\progress-jsdo-core-7.0.0.tgz
npm install
npm install @angular/core@8.0.0
npm install rxjs@6.5.3
npm install zone.js@~0.9.1
npm install @types/node@8
npm run build:ds
npm run build:jsdo-angular
npm run pack:jsdo-angular

Once you have build the packages for jsdo-core and jsdo-angular, then you can install the packages in your own projects by referring to the .tgz files:
* npm install <path>\JSDO\build\packages\progress-jsdo-core-7.0.0.tgz
* npm install <path>\JSDO\packages\ng-datasource\build\packages\progress-jsdo-angular-7.0.0.tgz
