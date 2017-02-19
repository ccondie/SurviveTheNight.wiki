# Overview

This design outlines the design for the finished product. The [MVP](Release-0.0.0-‐-MVP) is a single-player game and will not include the server-client relationship. However, the MVP's development will follow the design as closely as possible so that it will be a simpler matter of dividing the program into it's server and client components.

Our game will follow a basic Model-View-Controller pattern.

![!!!IMAGE NOT LOADED!!!](https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/design_document/MVC.png)

The product will use listen server, that run in the same process as the game client.

# User Interface

[[User Interface]]

# Model

This class diagram explains the relationship between the various classes we will use in our model. The Map will be sent from the server to the client only the first time. From there on out, only the TokenManager will be sent to the client's model as well as the TimeOfDay.

![!!!IMAGE NOT LOADED!!!](https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/design_document/model.png)

# Server Design

Below is a conceptual outline of how the Server will be designed to manipulate the model and update the clients.

![!!!IMAGE NOT LOADED!!!](https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/design_document/ServerController.png)

# Interface Methods

Communication between the server and the client will be with the WebSockets protocol. Below are the interface methods that will activate communication between the server and client.

![!!!IMAGE NOT LOADED!!!](https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/design_document/InterfaceMethods.png)

# Client Design

Below is a conceptual outline of how the Client Controller will manipulate the model based on user input. Colors correspond with the Client interface methods in the Server-Client interface diagram.

![!!!IMAGE NOT LOADED!!!](https://github.com/ccondie/SurviveTheNight/blob/master/wiki_assets/design_document/ClientController.png)

# Persistence
  
The game data will be persisted on a periodic interval as a precaution for failure and the data will also be persisted when the hosting player chooses to temporarily leave the game. These saved files can then be loaded to start the game where it was when last played. We will use Unity's serialization tools for saving and loading.