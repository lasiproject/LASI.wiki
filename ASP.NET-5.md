Currently, a version of the LASI web application is being developed to target the new ASP.NET 5.0 runtime. To setup development for the web app, the LASI.WebApp.xproj project, setup your environment as follows.

1. Install [Visual Studio 2015 update 1](https://www.visualstudio.com/en-us/news/vs2015-update1-vs.aspx)
2. Install [AspNet 5 Developer tools for Visual Studio 2015 Update 1](https://download.microsoft.com/download/B/0/A/B0AEBD7D-6979-4265-B1AC-A0B73618FB22/AspNet5.ENU.RC1_Update1.exe)
3. Install [MongoDB 3.* x64](https://www.mongodb.org/dr/fastdl.mongodb.org/win32/mongodb-win32-x86_64-2008plus-ssl-3.2.0-signed.msi/download)
4. Install the [jspm](http://jspm.io/) cli  by running ```npm install -g jspm```
5. Open a command window in the LASI.WebApp directory and run the following commands
    * ```npm install --only=dev```
    * ```jspm install```

Optionally, as LASI uses SystemJS to run TypeScript directly in the browser during development, you may want to disable "Compile on Save" in Visual Studio -> Options -> Text Editor -> TypeScript -> Project.
The reason for this is that Visual Studio 2015 currently ignores some Project Specific TypeScript settings. 