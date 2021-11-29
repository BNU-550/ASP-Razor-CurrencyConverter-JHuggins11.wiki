# CO550 ASP.NET Web Applications
### Logbook 4 by Jason Huggins
## Question 1 (12 marks) – Explain Git
_1. What is it?_<br>
_2. What is commit, push and pull?_<br>
_3. What is clone?_<br>
_4. What is branching?_<br>
_5. What is a pull request?_<br>
_6. What is an issue?_<br>

1. Git is a distributed version control system where code is stored in a repository that has the ability to track changes and make rollbacks to previous versions by keeping a version history, so if an issue turned up and developers need to revert back to a previous version, they can do so.
2. Commit puts the changes to your code in the repository on your local machine, while push will send those changes to the remote repository. Pull will get any changes from the remote repository and update your local copy.
3. Clone is used for taking a copy of a remote repository and storing it on your local machine.
4. Branches isolate code from the main branch so other features can be worked on without affecting the final product, such as wanting to experiment on features without committing it to the final version.
5. A pull request relates to branches where you can inform others about any changes you've made to the branch and also request feedback.
6. Issues are used to keep track of bugs, improvements or general feedback to code to maintain organisation. 

Reference: https://github.com/BNU-550/git-fundamentals-JHuggins11/blob/main/README.md [Accessed: 29 November 2021]

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Code minification involves shortening program code while retaining the same functionality, leading to a more efficient program and code that is easier to read/maintain.

## Question 3 (4 marks) – Explain what Bootstrap is 
_Why it is useful for building web interface layouts. How many columns is the Bootstrap grid system based on?_

Bootstrap is a framework that provides a myriad of tools to improve the appearance and functionality of front-end web applications, such as changing the design of buttons of a website's front-end within its HTML code. Its grid system is based on 12 columns that makes it flexible for a range of different layout sizes. 

## Question 4 (2 marks) – User Sign Up and Login
_Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?_

It would be very time-consuming to develop a new user registration and login system from scratch within ASP.NET when there is already a system in place within Visual Studio that can do that building process for you. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

"int?" indicates the parameter data type is a nullable data type, meaning the value given for "id" can be null and this wouldn't be permitted if it was "int id" instead. 

## Question 6 (8 marks) – Demonstrate your understanding of MVC

_a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm._<br>
_b) Where should your business logic predominantly reside? (Models, Views, or Controllers)_<br>
_c) Can you use C# code in your Views? (yes/no – and then explain)_<br>
_d) Explain the MVVM design pattern used by Razor Pages._<br>

a) Models form the classes storing the application's data (most of the time in databases), as well as dealing with all business logic in C# code. Views are responsible for displaying the application's front-end UI and use HTML. Controllers form the classes dealing with requests from web browsers, displaying Views and getting data from the Models.<br>
b) Business logic should predominantly reside in Models.<br>
c) It is possible to use C# code in Views but they must be written with a @ symbol at the beginning to mark it as code, then that section should be highlighted.<br>
d) MVVM stands for Model-View-ViewModel and similarly to MVC, it has Models for containing the application's business logic and Views for the front-end. UI. However, in the case of MVVM, it has a ViewModel rather than a Controller to give better organisation and functionality to the front-end UI.

References: 
* https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions-1/overview/understanding-models-views-and-controllers-cs [Accessed: 29 November 2021]
* https://scottlilly.com/c-design-patterns-mvvm-model-view-viewmodel/ [Accessed: 29 November 2021]