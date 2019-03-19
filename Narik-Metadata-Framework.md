# Narik Metadata Framework

Metadata is the heart of Narik. With metadata, you can control all parts of your application.
For example list and properties of your entities, how a component should be displayed,
where and when your data should be cached, the business for visibility of a component or command, 
how your data must be taken from a remote server, properties of all UI component and etc.

Metadata format in Narik is **JSON** And every module in Narik can have its own metadata.
You can load module metadata from static JSON file or dynamic JSON from a remote API.

## Metadata Features

### Inheritance

A metadata JSON can extend another metadata JSON. this feature can be useful when you have multiple modules
and these modules' metadata seems to be similar with a few differences. In this case, you create parent metadata
and every module extends from this metadata and applies its own.

This can be in this way

`{
"extends":"relative path to parent"
}`


### Imports
With Imports feature, you can use all or a specific part of another JSON in your JSON.
for example, you define all UiDefaults in one JSON and use it in another JSON files.

Imports:

`
"imports": {
    "$$dataInfo": "data-info.json",
    "$$toolbar": "tool-bars.json",
    "$$uiDefaults": "ui-default-options.json"
  }
`

Using Imported File:

`
"UiDefaultOptions": ["$$uiDefaults.select", "$$uiDefaults.data-table"]
`

In the above sample, you add "select" and "data-table" attributes value from "ui-default-options.json"
to your UiDefaultOptions' array.

Another sample:

`
 "dataInfo": "$$dataInfo.dataInfo"
`
in this sample you set your dataInfo with "dataInfo" attribute value  from "data-info.json"


### Variable

You can define variables and use them inside your JSON. event if variables are used in the parent.

Define a variable:

`"variables": {
    "@moduleHomePath": "../main-admin"
  }`

Using a variable:

`"menuItems": [{
        "title": "MainPage",
        "icon": "nb-e-commerce",
        "link": "@moduleHomePath",
        "home": true
      }]`


## Metadata Items

Narik metadata contains many predefined sections, also you can add your custom sections and access them with **MetaDataService**.

### translateItems

In this section, you specify localization files related to this module. These localization files will be downloaded
whenever your module loaded. If your module is a lazily loaded module, their localization files also will be loaded lazily.


for example:

`
"translateItems": ["staff-admin", "admin-share"]
`

You can find more information about Narik localization service  [Narik localization service](https://github.com/NarikMe/narik-angular/wiki/Narik-localization-service).

### dataInfo



### menuItems


### dataItems

### entities

### views

### uiDefaultOptions

### toolbars


### staticData
