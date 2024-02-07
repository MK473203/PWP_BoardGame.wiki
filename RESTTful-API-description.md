# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The BoardGame API is designed to serve as an interface for players to play a series of BoardGame matches, allowing them to play one turn in each, before being moved to another. Main functionality enables the players to submit their move(s) for a single turn in randomly selected match. This is done by accessing game state, player information, and move validation so the moves are inside the rules. Optionally the number of turns played in a match can also be tracked.

In addition to playing matches, the API also provides secondary functionality allowing users to spectate random ongoing matches, accessing essential data such as the current game state and player moves, updating them every time a player does a move and leaves the game.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

Users can request a game instance and play one turn. Players of a specific game instance are constantly changing, and same player can't be assigned to the same game two times in a row or ever to the opponent side. Each turn is validated by game logic, which also calculates the resulting game state. Game states are stored in the database, along with user account information. Users have a name and are identified using unique ID numbers. User can request global player- and game statistics, such as average game length and turns played by users. Game states have information on who has played on which side of the board, the current board state, which player made the previous move, and move history.

### Diagram of concept interactions:

![CONCEPT_diagram](https://github.com/MK473203/PWP_BoardGame/assets/71014372/f1766f2e-4ad4-4a2c-90d3-d93f63e08d7b)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

We will develop a desktop client and an auxiliary web service, which will make playing and spectating games easier for users (instead of sending messages through command line).

The auxiliary service offers functionality to spectate other users' games in real time by periodically fetching a specific game's state and sending it to the spectating user's client.

The client is a basic graphical user interface for playing and spectating games, which uses HTTP methods to send and receive game states from the main API and the auxiliary service, which are then represented graphically to the user. The client only sends the moves players make to the main API, which in turn checks if the move is legal and then responds whether the move was played or not. The client also handles logging in and viewing various statistics.


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

One API we found to be similar to ours is the Lichess.org API. Lichess is an open-source chess website/server, where anyone can make a free account and play chess with people on the internet. Most users use the official Lichess.org server to play, but it is also possible to host your own server.

The lischess.org API is an CRUD REST API. The API allows users to interact with the server in various ways using standard HTTP methods like GET, PUT, POST and DELETE. Users can, among other things, use the API to send and receive chess moves, import and export games to analyze them and create tournaments. Requests and responses from the API use json to represent data. The API follows the REST principles because it uses resource-based URLs, the previously mentioned HTTP methods and the json data format to statelessly communicate with clients. 

One client using this API is the [Berserk](https://github.com/lichess-org/berserk) python library, which makes it easier to use the Lichess API in python scripts by wrapping communication with the API into simpler python functions and datatypes. The overall functionality and naming scheme is still very similar to the web API. For example, making a move in a game can be done with a simple make_move(game_id, move)-command, instead of sending a POST request to the api endpoint `/api/board/game/{gameId}/move/{move}`.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing API uses and Related work|Markus|3 hours| 
|Writing overview and proofreading|Waltteri|2-3 hours| 
|Research on related work and adding missing information |Antti| 2-3 hours| 
|Writing main concepts and relations + diagram|Mikael|4 hours| 


## Action points from meeting 1

### - API Overview
    - Add motivation for our project idea

### - Main concepts
    - Diagram should visualize our project's concepts and their relations, not the system's architecture or endpoints

### - Related work
    - Client example should be more detailed ✅