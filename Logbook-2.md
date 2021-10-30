# CO550 ASP.NET Web Applications
### Logbook 2 by Jason Huggins

## Task 1 Razor Pages Movies (8 marks)

_Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:_

_ASP.NET Core 5.0 Razor Pages Movies Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>

_1. Successfully created a Razor Pages App_<br>
_2. Added a model_<br>
_3. Scaffolded the model_<br>
_4. Added your 3 favourite movies_<br>

_Screenshot your code and working UI where appropriate_

[GitHub code link](https://github.com/BNU-550/ASP-MVC-Movies-JHuggins11)<br><br>
![Task 1 Screenshot 1](https://github.com/BNU-550/ASP-MVC-Movies-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%201%20Screenshot%201.png)<br>
![Task 1 Screenshot 2](https://github.com/BNU-550/ASP-MVC-Movies-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%201%20Screenshot%202.png)<br>
![Task 2 Screenshot 3](https://github.com/BNU-550/ASP-MVC-Movies-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%201%20Screenshot%203.png)
 
## Task 2 MVC Movies (8 marks)

_Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:_

_ASP.NET Core 5.0 MVC Movies Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_1. Created an MVC App_<br>
_2. Added and model_<br>
_3. Scaffolded a model_<br>
_4. Added your three favourite movies_<br>

_Screenshot your code and working UI where appropriate_

[GitHub code link](https://github.com/BNU-550/ASP-Razor-Movies-JHuggins11)<br><br>
![Task 2 Screenshot 1](https://github.com/BNU-550/ASP-Razor-Movies-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%202%20Screenshot%201.png)<br>
![Task 2 Screenshot 2](https://github.com/BNU-550/ASP-Razor-Movies-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%202%20Screenshot%202.png)

## Task 3 Razor Pages Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:_

_ASP.NET Core 5.0 Razor Pages Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_5. Successfully setup the ASP.NET core web app_<br>
_6. Configured a model_<br>
_7. Scaffolded the model_<br>
_8. Initialised a database and seeded the database_<br>

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

[GitHub code link](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11)<br><br>
![Task 3 Screenshot](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%203%20Screenshot%201.png)

## Task 4 MVC Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:_

_ASP.NET Core 5.0 MVC Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_5. Successfully setup the ASP.NET core web app_<br>
_6. Configured a model_<br>
_7. Scaffolded the model_<br>
_8. Initialised a database and seeded the database_<br>

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

[GitHub code link](https://github.com/BNU-550/ASP-MVC-Contoso-JHuggins11)<br><br>
![Task 4 Screenshot](https://github.com/BNU-550/ASP-MVC-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%202%20Task%204%20Screenshot%201.jpg)

## Question 5 (1 mark)

_Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?_

Using the Entity Framework approach allows code to be automatically generated for you, such as adding database migrations and updating them to sync the C# code in the ASP.NET Core web app with the database tables, saving a ton of time as direct database querying would need it to be done manually every time.

## Question 6 (6 marks)

_Research the following concepts and explain in your own words what they are and how they differ from each other:_<br>
_- Database First_<br>
_- Model First_<br>
_- Code First_<br>

_(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)_

The above three concepts are the development approaches that can be taken with the Entity Framework. In Visual Studio:
- Database First auto-generates a data model with classes and properties and relates these to database tables. This information is kept in an .edmx file as XML. 
- Model First involves producing a model from scratch using Visual Studio's graphical designer tool, where the model and its relationships are stored in an .edxm file. Once ready, data definition language (DDL) statements will produce the database from that file. 
- Code First is the most ideal when developing new applications, as the Entity Framework can still be used without needing the graphical designer nor .edxm file, instead taking the C# code containing classes and properties to generate the database and should there already be an existing database, the Entity Framework can use that to generate the classes and properties in code. 

## Question 7 (2 marks): 

_Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?_

We're using the Code First approach as we are writing the C# code containing the classes and its properties at the start, then using the Entity Framework through scaffolding in Visual Studio to generate the database from our code. This allows us to keep the database and code synced together through the use of data migrations, saving a lot of time and hassle.