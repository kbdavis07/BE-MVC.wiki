# BE MVC Architecture


## BE.Core

**Models**
  1. Data Model
  2. Input Model
  3. View Model
 
**Repository **
   
  1. Unit of Work 
  2. Repository 
  3. EF
  4. Providers (Not supported by EF, XML,Object Databases, web services)
  5. Caching  (Server [Application Cache and Session] and Client Side [HTML5 Local storage and Cookies])



## BE.Web

  1. Controllers
  2. Views

  3. Plugins  
      1.Modules {Contains its own controller and views} [Like MVC Areas]
                (Admin,Accounts,Blog,Page, and etc like ECommerce or Forum) 
      
      2.Themes  {All Formatting CSS and etc is here} (Full Theme,CSS Skin)   
      3.Extensions         
      4.Widgets 

  4. App_Data (XML Storage)
  5. Scripts


