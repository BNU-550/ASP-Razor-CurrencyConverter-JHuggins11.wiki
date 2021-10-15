# CO550 ASP.NET Web Applications
### Logbook 1 (Unit 2) by Jason Huggins


## Task 1 (4 marks)

_Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. _

_Make sure that your form can only accept a valid email address, and displays a suitable error message if no name_
_is entered._

[GitHub code link 1](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Razor-CurrencyConverter/Pages/Index.cshtml)<br>
[GitHub code link 2](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Razor-CurrencyConverter/Pages/Index.cshtml.cs)     

![Name and email filled in](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%201%20-%20Screenshot%201.png)
<br>
![Email textbox empty](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%201%20-%20Screenshot%202.png)
<br>
![Different name and email entered](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%201%20-%20Screenshot%203.png)

## Task 2 (4 marks)

_Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script._ 

[GitHub code link 1](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Razor-CurrencyConverter/Pages/SimpleCurrencyConverter.cshtml)<br>
[GitHub code link 2](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Razor-CurrencyConverter/Pages/SimpleCurrencyConverter.cshtml.cs)

![Initial screen for currency converter](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%202%20-%20Screenshot%201.png)<br>
![Empty source amount](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%202%20-%20Screenshot%202.png)<br>
![Negative input](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%202%20-%20Screenshot%203.png)<br>
![Successful conversion](https://github.com/BNU-550/ASP-Razor-CurrencyConverter-JHuggins11/blob/master/Screenshots/CO550%20Logbook%201%20Task%202%20-%20Screenshot%204.png)

## Question 3 (2 marks)

_Explain the difference between client-side code and server-side code._

Client-side code is downloaded to the client's device and run by their web browser, whereas server-side code is run by the server. For client-side code, examples include HTML, CSS and JavaScript for formatting and data validation in forms. For server-side code, examples include ASP and PHP which can be used to make webpages dynamic, execute program code (e.g. C# and ASP.NET) and link to databases. 

## Question 4 (2 marks)
_What is the purpose of a database in a web application?_

Databases can store data sent by a web application, have data retrieved from them by web applications and can perform many functions such as querying to find specific records, sorting, filtering, create/amend/delete records and more. 

## Question 5 (4 marks)
_Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)_

Both ASP.NET Web Forms and ASP.NET Core Razor are frameworks, however Web Forms over time has been losing popularity to Razor due to factors such as its dependency on Windows, heavier emphasis on server-side scripting as opposed to client-side and the use of a ViewState in requests that sends data to the server, back to the client's web browser and the cycle repeats (MacDonald, 2020). Its dependency on Windows limited a web application's reach and ViewStates placed a big toll on performance as an excessive amount of data was being sent. (Team Stormpath, 2016)

ASP.NET Core Razor on the other hand is multi-platform (straightaway providing a bigger reach than Web Forms), modular so developers can select components based on what they need and can make the web application lighter as a result of not having excessive baggage forced on them, as well as it being easier to learn due to its cleaner syntax and much faster than Web Forms (Brind, 2019). On top of this, ASP.NET Core is open-source, has significantly better support for the cloud, for example, Microsoft Azure, and allows developers to have tighter monitoring/control of the number of dependencies in their web applications. (Ilyukha, 2021)

For modern web development that emphasises on performance, ease-of-use and flexibility with what it can do and work with, Razor is the most appropriate choice over Web Forms, especially with modern development leaning more towards using the cloud. 

References:
- MacDonald, M. (2020) _Did ASP.NET Web Forms Need to Die?_ Available at: https://medium.com/young-coder/did-asp-net-web-forms-need-to-die-4b7bce958aaa (Accessed: 9 October 2021)<br>
- Team Stormpath. (2016) _Has ASP.NET Core Killed Web Forms?_ Available at: https://stormpath.com/blog/dotnet-core-killed-web-forms (Accessed: 9 October 2021)<br>
- Brind, M. (2019) _Razor Pages: the Natural Successor to Web Forms_. Available at: https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms (Accessed: 9 October 2021)<br>
- Ilyukha, V. (2021) _What is the Difference between ASP.Net vs ASP.Net Core?_ Available at: https://jelvix.com/blog/asp-net-vs-asp-net-core (Accessed: 10 October 2021)