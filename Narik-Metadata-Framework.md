# Narik Metadata Framework

Metadata is the heart of Narik. With metadata, you can control all parts of your application.
For example list and properties of your entities, haw a component show be displayed,
where and when your data should be cached, the business for visibility of a component or command, 
how your data must be taken from a remote server, properties of all UI component and etc.

Metadata format in Narik is **JSON** And every module in Narik can have its own metadata.
You can  load module metadata from static json file or dynamic json from a remote api.

## Metadata Features

### Inheritance

A metadata json can extend another metadata json. this feature can be useful when you have multiple modules
and these modules' metadata seems to be similar with afew differnce. In this case you create a parent metadata
and every modules exteneds from this metadadata and apply its own.

This can be on this way

`{
"extends":"relative path to parent"
}`


