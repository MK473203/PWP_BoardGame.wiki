# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|GameCollection|/games/|Resource for handling games|GET/POST |GET/POST|
|GameItem |/games/<int:game_id>|Resource for handling getting, updating and deleting game instance information.|GET/PUT/DELETE|GET/PUT/DELETE|
|RandomGame|/games/random/<game_type:game_type>|Resource is used to retrieve a random active game without an active player|POST|POST|
|GameTypeCollection|/game_types/|Resource for handling game types|GET/POST|GET/POST|
|GameTypeItem|/game_types/<game_type:game_type>|Resource for handling getting, updating and deleting existing game type information.|GET/PUT/DELETE|GET/PUT/DELETE|
|UserCollection|/users/|Resource for handling user creation. Admins can also get a list of all users.|GET/POST|GET/POST|
|UserItem|/users/<user:user>|Resource for handling getting, updating and deleting existing user information.|GET/PUT/DELETE|GET/PUT/DELETE|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

Solved errors:
 - The GamePlayers table rows were changed to cascade delete when users or games were deleted, as setting them to null would cause rows to not be unique
 - Tic-tac-toe input logic did not catch out-of-bounds values
---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

Addressability: The addresses of the api are split into 3 branches Users, Games and Game types. Each one has a collection resource at the base address where you can query all of the items and make new ones. Each branch also has a Item section where you specify the id of the wanted Item you can then make changes to by adding the id at the end of the address. Finally there is the RandomGame resource which is under games and random and you need to add the name of the wanted game type as the last part of the address.

Uniform interface: The get method is the most common method included in all resources which returns relevant information on the resource. For example [GET]/games/ returns a list of all games in the database. The post method is used in all collections to add wanted new items into the database. For example [POST]/games/ creates a new game into the database with a given type and starting player which must be given in the json request. The put method is used to update information in all Item resources. For example [PUT]/game_types/<game_type:game_type> will change either or both of the name and default state of an existing game type depending on if the name or defaultstate fields exist in the json request. Finally the delete method can be used on any Item resource to remove the wanted entry from the database by specifying the wanted id or name. For example [DELETE]/users/<user:user> will remove the user with the specified username from the database.

Statelessness: None of the methods store any information about the client at any point and the application must submit any and all relevant information with each and every request. For example the server doesn't know which accounts are signed in since to make a request that requires authentication the user information of the user sending the request must be within the request itself so it will be checked every time a request is made.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

There are three URL parameters where a converter can be used but for one of them it wouldn't make the url any easier to understand. Gametype and users have converters so that names can be used in the url and games don't have a converter due to the only unique feature being the integer id. Making a converter for games would take more than 3 lines of code which is what is currently used to get the game object in all methods total for negligible gain.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

Both User and GameType have a simple JSON schema that is used in the creation of said objects. Both have two required fields (name and either defaultState or password). As all of these columns are strings that have a character limit of 64 in the database, the schema validates the type and length of the required fields (the length of passwords are validated elsewhere alongside with other password requirements).

Game has two different JSON schemas. One for users to make moves in their games and one for admins to (currently) override the currentPlayer field of game instances. The move making schema has two required fields, "move" and "moveTime". The "move" field is currently not restricted in any way, since the format of moves change depending on the game type. The "moveTime" field is only required to be an integer, as it signifies the amount of seconds the user took to make the move.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

The following resource classes' GET methods use caching (timeout in parentheses): GameTypeCollection (None), GameTypeItem (None), UserCollection (15 min) and UserItem (5 min). The cache for game types does not not have a time limit since the information of game types will likely be changed very rarely. The cached results are manually cleared when game types are created, updated or deleted. User information caches do expire after some time, as this information is expected to change fairly frequently. UserItem cache is also manually cleared when an user updates or deletes their information.

The rest of the GET methods (GameCollection and GameItem) do not use caching since their information changes way too frequently to gain any advantage from caching.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

Most of the authentication for the API is done via basic username/password authentication. When an user is created by anyone with the POST method in /api/users/, the created username and password can be used as http header fields to use resources that require authentication. Current resource classes (and methods) that require this kind of login authentication are: UserItem (GET, PUT, DELETE), GameItem (PUT) and RandomGame (POST). Depending on the functionality these methods can either be accessed by any user (RandomGame) or just one specific user (others, since the data the method gives access to is 'owned' by a single user).

The API also has a singular admin API key, which can be used to access the following Resource class methods: UserCollection (GET), GameCollection (POST), GameItem (PUT, DELETE), GameTypeCollection (POST), GameTypeItem (PUT, DELETE). This key will not be widely distributed, as it is only supposed to be in the hands of a few admin personnel. For them, the key can be given using any secure communication channel.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing the wiki and coding converters and game resources|Antti Korpi|10 hours| 
|Coding game logic|Mikael Marin|15 hours| 
|Api resources, authentication, caching, extra stuff on wiki|Markus Komulainen|20 hours| 
|Tests|Waltteri Rasila|10-15 hours| 


