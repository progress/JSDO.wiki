# Stater Template FAQ
###
* [How do I add authentication?](https://github.com/progress/JSDO/wiki/Starter-Template-FAQ#How-do-I-add-authentication?)
* [Test](https://github.com/progress/JSDO/wiki/Starter-Template-FAQ#Test)

## How do I add authentication? 

Basic and form authentication are currently supported. Demo services are provided and available for public use.  

Open file jsdo.settings.ts:
```
yourapp
└───app 
    └───shared 
        |   jsdo.settings.ts
```
Replace the following values in jsdo.settings.ts in the JsdoSettings class:  

Basic:
```
// BASIC JSDOSettings
// login to app:
// user: basicuser
// password: basicpassword
    static serviceURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesBasic";
    static catalogURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesBasic/static/SportsService.json";
    static authenticationModel = "Basic";
```
Form:
```
// FORM JSDOSettings
// login to app:
// user: formuser
// password: formpassword
    static serviceURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesForm";
    static catalogURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesForm/static/SportsService.json";
    static authenticationModel = "Form";
```

## Test