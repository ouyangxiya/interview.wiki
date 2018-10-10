### MVC
View and Model never talk to each other directly. They communicate via Controller
![](https://cdn-images-1.medium.com/max/2000/0*EDf9kU5lyIewgAoV.png)

Firstly, the problem that MVC causes is, it fails to follow the single responsibility paradigm and resultantly causes MVC (Massive View Controllers). According to MVC, Controller is the mediator between the View and the Model. This forces controller to handle numerous responsibilities (view lifecycle, user interaction, server requests, and responses handling notifications). 
Secondly, MVC makes it difficult to test the unit test cases. The controller updates the view directly inside.

MVC still works well in many cases where user interface is simpler and controller needs to handle less responsibility but it fails miserably for complex user interfaces.


### MVVM
![](https://cdn-images-1.medium.com/max/1600/0*lF2hQpgjPUp6kpF6.png)