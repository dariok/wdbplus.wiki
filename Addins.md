## Intro

wdbplus comes with a addin-mechanism that allows to extend the functionality beyond what the structure that is already there.

### How to set it up
Inside `edoc/addins` create your addin-folder. This folder might not be there on a fresh install of wdbplus.


    edoc
     ├─addin
     ├─admin

and inside that set up your addin-structure.

### Mandatory files
While the structure is quite flexible, three files are mandatory for a basic addin:


    addin
     ├─addin.xqm <-- mandatory file
     ├─view.xql <-- mandatory file
     ├─main.html <-- mandatory file
     ├─addin.css
     ├─addin.js
     ...

#### addin.xqm
This file contains the xquery-logic for the addin.
Minimal file:
```xquery version "3.1";

module namespace wdbadd = "https://github.com/dariok/wdbplus/addins";
import module namespace request = "http://exist-db.org/xquery/request";
declare default element namespace "http://www.tei-c.org/ns/1.0";

declare function wdbadd:main($model as map(*)) as element()+ {
    <html>
        <head>
            <title>Debugging</title>
        </head>
        <body>
            <p>Checking if $model is a map: {if ($model instance of map(*)) then "Yes, it's a map" else "No, it's not a map"}</p>
            
            { wdbadd:header($model) }
            { wdbadd:aside($model) }
            { wdbadd:getMain($model) }
            <h1>The test function</h1>
          
        </body>
    </html>
};
```
the wdbadd:main provides the output-structure for the addin, while the other functions can be specified to create a more versatile website.

#### main.html
This is just a wrapper file that enables a view on the addin.
content:
```
<body data-template="templates:surround" data-template-with="templates/function.html" data-template-at="container">
    <main data-template="wdbAddinMain:body"/>
</body>
```

#### view.xql 
Defines the view specifics. I.e. not every addin wants to return a html5-view.

```
(:~
 : Replacement for view.xql used only when viewing LP
 : Includes fewer modules to be imported reducing time to compile and execute
 :)
xquery version "3.1";

declare namespace output = "http://www.w3.org/2010/xslt-xquery-serialization";

import module namespace templates = "http://exist-db.org/xquery/html-templating";
import module namespace wdbfp     = "https://github.com/dariok/wdbplus/functionpages" at "/db/apps/edoc/modules/function.xqm";

declare option output:method "html5";
declare option output:media-type "text/html";

let $config := map {
    $templates:CONFIG_APP_ROOT:      "/db/apps/edoc",
    $templates:CONFIG_STOP_ON_ERROR: true()
}

(:
 : lookup-function for use by the templating system etc. are copied from generic view.xql
 :)
let $lookup := function($functionName as xs:string, $arity as xs:int) {
    try {
        function-lookup(xs:QName($functionName), $arity)
    } catch * {
        ()
    }
}

let $content := request:get-data()
return
    templates:apply($content, $lookup, (), $config)
```
