### MVC
View and Model never talk to each other directly. They communicate via Controller
![](https://cdn-images-1.medium.com/max/2000/0*EDf9kU5lyIewgAoV.png)

Firstly, the problem that MVC causes is, it fails to follow the single responsibility paradigm and resultantly causes MVC. What? MVC causes MVC? Yes, MVC (Model-View-Controller) causes MVC (Massive View Controllers). According to MVC, Controller is the mediator between the View and the Model. This forces controller to handle numerous responsibilities. 
