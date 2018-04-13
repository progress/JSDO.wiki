# Stater Template FAQ
###
*How do I add authentication?  
Basic and form are currently supported.
1. open file jsdo.settings.ts:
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
    static serviceURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesBasic";
    static catalogURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesBasic/static/SportsService.json";
    static authenticationModel = "Basic";
```
Form:
```
// FORM JSDOSettings
    static serviceURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesForm";
    static catalogURI = "https://oemobiledemo.progress.com/OEMobileDemoServicesForm/static/SportsService.json";
    static authenticationModel = "Form";
```