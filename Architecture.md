# BE MVC Architecture

Architecture is physically broken down and organized by each Function within BlogEngine.net and then by Separation of Concern for Each Function.

Example: Post  (Function)

Post (Function) All of the code and resources require to make Post (Function) work is physically contained within the /Post Folder.

This includes all of the models, data, controllers and web pages (views) needed for it to work. 

This allows BlogEngine.Net to be fully modular and can easily switch out "Functions" if needed at any time without having to dig through out the application to get rid of code remains from a function that was removed.

This also helps with updating future versions, all that is needed is to update the specific part and that is it instead of doing a full application update for some few areas.

Updates now can just directly target the Function being updated and that is it.

At run time on server each "Function" would be a compiled .DLL file which contains all of the resources it need to operate.

Functions would be physically located in the /Plugins  Folder



 /App_Data    <--- All Files that need write permissions are stored in the /App_Data folder
      

      /Storage


      /Plugins
             
            /Modules
            
                 /Post






## BE.Core   (Only contain parts that are shared with other "Functions" in application)

Mostly Generic Classes that are shared through out the application.

Each Section is written as a Nuget Package using MEF

# Models

## Business Logic Layer (BLL)
  
      1. Data Model
  
      2. Input Model
  
      3. View Model
 
## Data Access Layer (DAL) 
   
         1. Unit of Work 
  
         2. Repository 
         
         3. EF

         4. Providers (Not supported by EF, XML,Object Databases, web services)
  
         5. Caching  (Server [Application Cache and Session] and Client Side [HTML5 Local storage and Cookies])





## API

## Utilities  (Tools) 

**Base Areas**

### Admin  (MEF Nuget Package within BE.Core?, used as Base Function for other Functions)


### Security


### File System

### Logging










## BE.Web     

  1. Controllers
  2. Views

  3. Plugins ("Functions" See below later down page) 
      1.Modules {Contains its own controller and views} [Like MVC Areas]
                (Admin,Accounts,Blog,Page, and etc like ECommerce or Forum) 
      
      2.Themes  {All Formatting CSS and etc is here} (Full Theme,CSS Skin)   
      3.Extensions         
      4.Widgets 

  4. App_Data (XML Storage For Entire Application) ? or within each function
  5. Scripts














### "Functions"  Plugins

Each "Function" of the web application is put into Nuget Packages which uses MEF.

Architecture is Organize by Function first then by Separation of Concern (BLL,DAL,Web, and etc).

Example: Post

------------------------
Nuget Package Contents
------------------------
Post.nuget
  Post.xml  (Nuget Feed Information)

  Setup (Contains all of the Database Scripts needed, deleted by system once completed successful install)

  BE.Post.DLL   (Compiled Post Source Code)
--------------------

BE.Post.DLL  <--- Full Source Code not compiled contains:

/Admin  <-- Base Module inside of Post inherits from BE.Core.Admin Nuget Package
    
    1.Models  (Editor,Post, and etc)

    2.Controllers (Post,Edit and etc)  MainSite/Admin/Post/Edit  <-- Controller Factory ?

    3.Views  (Base Admin section views of Admin within site Admin)
         post.cshtml   

/Models
    
    A. Business Logic Layer (BLL)  <-- Base is at BE.Core.BLL   
  
    B. Data Access Layer (DAL)    <-- Base is at BE.Core.DAL   

    C. View Models (VM)  {If needed combines BLL to return to view if more than one model is needed}


/Controllers   (MainSite.com/Post/{Action}/ {ID} )

/Views ?  (Default Post Theme in case Website does not have a theme) Otherwise get from /themes/{Current}




Anything that a "Function" need is self-contained within the Function, it can also use external sources using the source API, can also be internal within the application like another Plugin.


Function code would not be in many different locations in the application.

Like currently code for Post in BE is located in many different locations:

BE.Core

BE.Web

All functions need to have all code self-contain within itself.

If 3 or more functions share the same code it should then be factor into the BE.Core to be shared.

Other wise if only 2 share then they can consume code from each other. 

End goal for BE.Core is to be as small as possible and only used as "glue" to hold the application together, does not provide overall functionality of entire application.

Only share code in the BE.Core that are common with other functions and to help reduce the size of each function.

Specific code for a function should only be within that function.



