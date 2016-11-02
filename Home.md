# stuktur sama dengan sebelumnya
```
core
-----db
-----oauth
-----user
Module
----Module A
----Module B
----Module C
```
# module import di core

core standar > fungsi CROD
```
Core
... DB
... Export function
... Routing > auth khusus user
```

SANDBOX
```
module A
--- manifest.json
--- init
--- kontroller
--- module skrip
```
auth jadi core module

manifest.json
```json
{
    name : "hello",
    nameFull : "Hellow Word",
    description : "just function for fun",
    package : "module",
    private : false
}
```
key | value | description
---|---|---
name | string | nama module 
nameFull | string | nama full dari module
description | string | description module
package | module,core | jenis module
private | int | sandbox preference