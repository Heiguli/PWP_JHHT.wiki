# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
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


| Resource Name | Resource URL | Resource Description | Supported Methods | Implemented |
|---|---|---|---|---|
| Artists Collection | http://localhost:5000/Beatify/api/v1/artists | Collection of all artists | GET, POST, DELETE | Yes |
| Artist Item | http://localhost:5000/Beatify/api/v1/artists/\<id\> | A single artist | GET, PUT, DELETE | Yes |
| Albums Collection | http://localhost:5000/Beatify/api/v1/albums | Collection of all albums | GET, POST | Yes |
| Album Item | http://localhost:5000/Beatify/api/v1/albums/\<id\> | A single album | GET, PUT, DELETE | Yes |
| Tracks Collection | http://localhost:5000/Beatify/api/v1/tracks | Collection of all tracks | GET, POST, DELETE | Yes |
| Track Item | http://localhost:5000/Beatify/api/v1/tracks/\<id\> | A single track | GET, PUT, DELETE | Yes |
| Users Collection | http://localhost:5000/Beatify/api/v1/users | Collection of all users | GET, POST, DELETE | Yes |
| User Item | http://localhost:5000/Beatify/api/v1/users/\<id\> | A single user with playlists | GET, PUT, DELETE | Yes |
| Playlists Collection | http://localhost:5000/Beatify/api/v1/playlists | Collection of all playlists | GET, POST, DELETE | Yes |
| Playlist Item | http://localhost:5000/Beatify/api/v1/playlists/\<id\> | A single playlist with tracks and users | GET, PUT, DELETE | Yes |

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
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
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
:pencil2:
We wrote comprehensive test cases for each API endpoint and identified key improvements in validation, error handling, and hierarchical resource setup.

* **Strict Data Constraints:** Enforced required fields and correct data types to prevent invalid inputs (e.g., string instead of integer for `artist_id`).
* **Error Response Refinement:** Standardized proper HTTP status codes like 415, 404, and 400 instead of allowing generic server crashes.
* **Hierarchical Resource Setup:** Ensured dependent resources (Artist → Album → Track) are created first before testing related endpoints.


---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---
✏️ **Addressability**: Resources in the Beatify API have unique URLs that point to their specific addresses. We explicitly use URL converters (e.g., `<int:id>`) in our routing to handle accessing both collections and individual objects securely and accurately. For example:

* `/Beatify/api/v1/artists` accesses the collection of all artists.
* `/Beatify/api/v1/tracks/<int:id>` accesses a specific track, automatically converting the extracted ID into an integer for the API to process (e.g., `/tracks/1`).

✏️ **Uniform Interface**: Our API consistently uses standard HTTP methods and JSON for all resources:

* **GET**: Retrieves resources. Example: `GET /Beatify/api/v1/albums` returns a list of albums.
* **POST**: Creates new resources. Example: `POST /Beatify/api/v1/artists` with `{"name": "Eminem"}` creates an artist.
* **PUT**: Updates existing resources. Example: `PUT /Beatify/api/v1/playlists/1` with new data updates the playlist or adds a track to it.
* **DELETE**: Removes resources. Example: `DELETE /Beatify/api/v1/users/3` deletes user 3.

All resource operations follow predictable patterns across the API.

✏️ **Statelessness**: The API is stateless; it doesn't store client session data between requests. Each request contains all information needed to process it independently. For example, updating a playlist via `PUT` requires both the playlist ID in the URL (`/Beatify/api/v1/playlists/1`) and the required data in the request body (`"track_id": 5`). The server relies solely on this provided payload without remembering previous interactions.

✏️ **Connectedness**: The API provides relationships and links to help navigate resources:

* The root endpoint (`GET /`) provides a discoverable index with direct links to all top-level collections (Artists, Albums, Tracks, etc.).
* Related resources are interconnected. For example, retrieving a playlist (`GET /Beatify/api/v1/playlists/1`) returns its metadata along with the details of its associated tracks and owners, easily allowing the client to construct subsequent requests.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
``` 
Hidayat use of Ai
- I have 5 resources which are artists, tracks, albums, users and playlists in each resource get put and delete is supported so Create me a testing template for each resource and use I am using python flask API.
"it gives me template and later I modify it according to our API"
- Setup.py is generated by Ai
- Got some help in Readme.md file as well

Teemu use of AI:
- While adding docstrings, asked chatGPT: I have a method that returns 
{"message": f"Album {name} created successfully"}, 201
, how would you describe the return type in a docstring?

Jalal use of AI:
- While writing parts of Wiki, asked for reference on how to format the doc, for example I asked "<Content of the wiki section sample>, how can I format our content based on the API" and based on the example provided, I have rewritten the sections in the WIKI.

Heikki's use of AI:

ChatGPT was used, which is free, and it fits the allowed AI usage of the course. AI was used for: 

Clarifying API related questions like questions related to Flask-RESTful architecture

Understanding REST principles (uniform interface, statelessness, addressability)

Refactoring project structure into multiple files

Explaining error messages and debugging issues

All code was reviewed and modified by Heikki to ensure understanding and correctness.

-Prompts used were mainly conceptual questions about:

-Flask project structure

-Resource class design

-REST best practices

-SQLAlchemy relationships

```

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Playlist, Tests, ReadMe| Hidayat | approx 5 hours| 
|User Resource, Tests, Wiki| Jalal | approx 4 hours|  
|Implemented album resource| Teemu | 3 hours| 
|Added docstrings to resources and improved pylint score| Teemu | 3 hours |
|Implemented track, artist resource|Heikki|2 hours|


