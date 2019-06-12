* First Include ko.extend.js in your Scripts Folder.
* In ResourceManifest,cs page define script 
`manifest.DefineScript("ko.extend")`
                `.SetUrl("ko.extend.js" + version)`
                `.SetDependencies("mcconnect.supportingScripts");`
* Include in your cshtml page like  `Script.Require("ko.extend").UseDebugMode(true);`

And... Use Features.
Thankyou..
