# BE MVC Architecture


## BE.Core   (Only contain parts that are shared with other "Functions" in application)

Mostly Generic Classes that are shared through out the application.

**Business Logic Layer (BLL)**
  1. Data Model
  2. Input Model
  3. View Model
 
**Data Access Layer (DAL) **
   
  1. Unit of Work 
  2. Repository 
  3. EF
  4. Providers (Not supported by EF, XML,Object Databases, web services)
  5. Caching  (Server [Application Cache and Session] and Client Side [HTML5 Local storage and Cookies])

## API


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

Organize Architecture by Function first then by Separation of Concern (BLL,DAL,Web, and etc).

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
