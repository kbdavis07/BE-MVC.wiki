These are some rough basic features that should be included in BE MVC.


1. Entity Framework (Code First)

2. Modular with Managed Extensibility Framework (MEF) and Nuget Organized by Function then Separation of    Concern (SoC).

Example: Plugin / Module / Post

BE.Post.DLL    <--- Function
------------
Separations of Concern below:

/Controller   

/Model

/Views

/API

/Setup  <--- Not complied deletes after install


All compile into a Single DLL  [BE.Post.DLL] that goes in the

/Plugins/Module/Folder <----- 

/Plugins/Module/Post

/Plugins/Module/Page

/Plugins/Module/Admin

/Plugins/Module/Accounts


Extensions and Widgets that belongs to a Plugin when it's Parent {Module} is uninstalled all associated
plugins that belong to it is also uninstalled.

This have a true "Clean" uninstall.  


3. Have repository support for XML,and other data sources not supported by EF. 
4. Option to have URL's without /post or /page   Http://MainWebsite.com/Page   or Http://MainWebsite.com/Post
5. Intelsense Support in Visual Studio for all elements of BE.
6. Application Installer Wizard for installing BE, which deletes all script files after done.

7. Module,Plugins,Extensions development like http://www.bettercms.com/documentation/modules-for-developers
   database scripts are within the Package and it updates when installed, user don't have to do it manually.

8. Offline and HTML5 Local Storage functionality. 

9. Cache Static Files [CSS,JS,HTML pages] using subdomain, with settings from Admin. 

    [https://github.com/madskristensen/StaticWebHelper](https://github.com/madskristensen/StaticWebHelper)
 
10. Move as much web.config out to be edited and controlled only by Admin side, no need to manually edit web.config file for anything.

11. All customizations needed for Blog can be done through Admin Section, no need for manual editing using Visual Studio.


12. Built-in Theme Editor in /admin/theme/editor

13. Fire and Forget Recurring Jobs (Tasks) with HangFire [(http://hangfire.io)](http://hangfire.io)

