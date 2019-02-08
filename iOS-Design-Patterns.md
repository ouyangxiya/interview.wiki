### MVC
View and Model never talk to each other directly. They communicate via Controller
![](https://cdn-images-1.medium.com/max/2000/0*EDf9kU5lyIewgAoV.png)

Firstly, the problem that MVC causes is, it fails to follow the single responsibility paradigm and resultantly causes MVC (Massive View Controllers). According to MVC, Controller is the mediator between the View and the Model. This forces controller to handle numerous responsibilities (view lifecycle, user interaction, server requests, and responses handling notifications). 
Secondly, MVC makes it difficult to test the unit test cases. The controller updates the view directly inside.

MVC still works well in many cases where user interface is simpler and controller needs to handle less responsibility but it fails miserably for complex user interfaces.


### MVVM
![](https://cdn-images-1.medium.com/max/1600/0*lF2hQpgjPUp6kpF6.png)
ViewModel is the new component here, responsible for the non-UI related handling.
In MVVM though, a view model, as its name suggests, is the view specific representation of the model. View owns a view model which in turn owns a model. A small example of a view model’s data processing could be, a model may have a timestamp in millis but a view would want to represent that in a user-friendly manner. In this case, the view model would be responsible to convert the timestamp(millis) to the formatted date string.  To achieve binding efficiently, developers have started chaining MVVM with the reactive approach( a better way to implement binding than through KVO or notifications)

### VIPER 
One feature, one module. For each module VIPER has five (sometimes four) different classes with distinct roles. No class go beyond its sole purpose. These classes are following.

View: Class that has all the code to show the app interface to the user and get their responses. Upon receiving a response View alerts the Presenter.

Presenter: Nucleus of a module. It gets user response from the View and work accordingly. Only class to communicate with all the other components. Calls the router for wire-framing, Interactor to fetch data (network calls or local data calls), view to update the UI.

Interactor: Has the business logics of an app. Primarily make API calls to fetch data from a source. Responsible for making data calls but not necessarily from itself.

Router: Does the wire-framing. Listens from the presenter about which screen to present and executes that.

Entity: Contains plain model classes used by the interactor.

Below shows a simple diagram of VIPER
![](https://cdn-images-1.medium.com/max/2600/1*-Mfew6qvLQ-t-DSOkY23Aw.png)