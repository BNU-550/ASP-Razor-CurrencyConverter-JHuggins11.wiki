# CO550 ASP.NET Web Applications
### Logbook 3 by Jason Huggins
## Task 1 (4 marks) – Scaffolding
 
_Research and explain what ASP.NET Scaffolding is and why it is useful_

ASP.NET Scaffolding is a framework within Visual Studio that allows code to be automatically generated for ASP.NET web applications (e.g. MVC, Razor), forming the CRUD operations that relate to the web application's database. Instead of having to write all the code manually which is time-consuming, scaffolding does this process for the developer and makes it streamlined for creating new pages linked to the database, performing sorts, filters etc. 

Reference: https://www.dotnettricks.com/learn/mvc/understanding-aspnet-mvc-scaffolding [Accessed: 5 November 2021]

## Task 2 (8 marks) – Showing Related Data

_[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)_<br>
_[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)_

_Modify the Student Details page so that it shows the student details together with their enrolled course details on the one page/view_

[GitHub code link](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11)<br><br>
![Task 3 Details](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%203%20Task%203%20Screenshot%203.png.jpg)<br>

## Task 3 (4 marks) – Over posting

_Explain what over posting is and how to protect against it._

Over posting or mass assignment is a type of attack targeting ASP.NET Core web applications where a malicious user exploits the model binding of MVC by manipulating HTML code (e.g. of a form) or certain tools to grant themselves administrator access. Some ways to protect against it is using data annotations to enforce data validation in models, "BindAttribute" on the page's IActionResult method to make a whitelist of properties bound from incoming requests and/or having a base class which the other models inherit from.

Reference: https://andrewlock.net/preventing-mass-assignment-or-over-posting-in-asp-net-core/ [Accessed: 8 December 2021]

## Task 4 (20 marks) – Sort, Filter, Paging and Group

_Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)_

_Provide evidence for the following in the form of screenshots:_

_-	Sorting students_<br>
_-	Searching or filtering students_<br>
_-	Paging the student results_<br>
_-	Student statistics page_

[GitHub code link](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11)<br><br>
![Task 4 Sorting by Name](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%203%20Task%204%20Screenshot%201.png.jpg)
<br>
![Task 4 Sorting by Enrolment Date](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%203%20Task%204%20Screenshot%202.png.jpg)
<br>
![Task 4 Searching](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%203%20Task%204%20Screenshot%203.png.jpg)
<br>
![Task 4 Statistics](https://github.com/BNU-550/ASP-Razor-Contoso-JHuggins11/blob/master/Screenshots/CO550%20Logbook%203%20Task%204%20Screenshot%204.png.jpg)