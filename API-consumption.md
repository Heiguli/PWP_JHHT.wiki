# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

The client application is implemented based on Streamlit front end for the Beatify REST API. The goal of the client is to provide an easy way to browse, create, update, and delete music resources and see analytics coming from the auxiliary service.

Why this application:

- A central system to manage all resource actions for example Artists, Albums, Tracks, Users, Playlists updating,deleting and adding in one UI.
- it shows a dashboard visualization and charts for quick monitoring of music data.
- It exposes recommendation and analytics features without overloading the core API.

Functionality provided by the RESTful API and used by the client:

- Collection operations via core API:
	- `GET /artists`, `POST /artists`
	- `GET /albums`, `POST /albums`
	- `GET /tracks`, `POST /tracks`
	- `GET /users`, `POST /users`
	- `GET /playlists`, `POST /playlists`
- Item operations via core API:
	- `GET /{resource}/{id}`, `PUT /{resource}/{id}`, `DELETE /{resource}/{id}`
- Auxiliary endpoints consumed by the client:
	- `GET /` (service health/metadata)
	- `GET /analytics/summary`
	- `GET /analytics/top-artists`
	- `GET /recommendations/user/{user_id}`

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: *Draw your diagram here including a discussion of use cases*

```mermaid
sequenceDiagram
	actor U as User
	participant C as PWP_JHHT Client
	participant B as Beatify API
	participant A as Auxiliary Service

	U->>C: Configure API base URLs

	U->>C: Open Main dashboard
	C->>A: GET /analytics/summary
	A-->>C: Summary metrics
	C->>A: GET /analytics/top-artists
	A-->>C: Top artists

	U->>C: Open core resource page
	C->>B: GET /{resource}
	B-->>C: Resource list

	U->>C: Create resource
	C->>B: POST /{resource}
	B-->>C: Created message

	U->>C: Update resource
	C->>B: PUT /{resource}/{id}
	B-->>C: Updated message

	U->>C: Delete resource
	C->>B: DELETE /{resource}/{id}
	B-->>C: Deleted message

	U->>C: Request recommendations
	C->>A: GET /recommendations/user/{id}
	A-->>C: Recommendation list
```

Use case to API resource mapping:

| Use case | API resource(s) |
|---|---|
| List artists/albums/tracks/users/playlists | `GET /artists`, `GET /albums`, `GET /tracks`, `GET /users`, `GET /playlists` |
| View a single entity | `GET /{resource}/{id}` |
| Create an entity | `POST /{resource}` |
| Update an entity | `PUT /{resource}/{id}` |
| Delete an entity | `DELETE /{resource}/{id}` |
| Show dashboard summary | `GET /analytics/summary` |
| Show top artists chart | `GET /analytics/top-artists` |
| Show recommendations for user | `GET /recommendations/user/{id}` |

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

```mermaid
flowchart TB
	A["Sidebar<br/>API/AUX URL <br/>Nav Buttons"] 
	--> B[Main Dashboard]
	A --> C[Core Service]
	A --> D[Aux Service]

	B --> B1[Overview]
	B --> B2[Data Composition]
	B --> B3[Top artists ]
	B --> B4[Track insight]

	C --> C1[Artists page]
	C --> C2[Albums page]
	C --> C3[Tracks page]
	C --> C4[Users page]
	C --> C5[Playlists page]

	C1 --> C1F[CRUD + Data View]
	C2 --> C2F[CRUD + Data View]
	C3 --> C3F[CRUD + Data View]
	C4 --> C4F[CRUD + Data View]
	C5 --> C5F[CRUD + Data View]

	D --> D1[Overview]
	D --> D2[Analytics summary]
	D --> D3[Top artists]
	D --> D4[Recommendations]
```

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

- Primary navigation is located sidebar through service tabs (Main/Core/Aux).
- Main is read only in which different metrics are there.
- Core contains CRUD flows of operations.
- Aux contains analysis and recommendation endpoints.

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

Implemented client location:

- `API_Client_Auxiliary_service/PWP_JHHT_CLIENT`

Main implementation details:

- `app.py`: Streamlit UI, screen navigation, dashboard visualizations, CRUD forms.
- `api_client.py`: request wrapper class for core API and auxiliary service.
- `requirements.txt`: external dependencies (`streamlit`, `requests`, `pandas`, `altair`).
- `README.md`: setup, run, and lint instructions for the client.

- The client error handling for example HTTP errors, request exceptions.
- The core resource pages support all required CRUD actions.
- The dashboard and auxiliary tabs demonstrate API consumption beyond plain CRUD.

Screenshots:

![alt text](./uploads/dashboard.png)

![alt text](./uploads/Artists.png)

![alt text](./uploads/Artists.png)

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: *Write your description here*

The auxiliary service is a Flask service which helps the main API so that client does not need to implement heavy tasks.

waht it do:

- it summarized analytics from multiple core resources.
- Compute artist ranking based on derived track counts.
- Produce recommendations to users using playlist.

How it works:

- it reads data from Beatify core API endpoints that is `artists`, `albums`, `tracks`, `users`, `playlists`.
- it provides a very simple endpoints which is consumed directly by the Streamlit client application.
- Acts as a separate analytical layer while keeping the core API focused on CRUD.

Service endpoints:

- `GET /`
- `GET /analytics/summary`
- `GET /analytics/top-artists`
- `GET /recommendations/user/{user_id}`

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

```mermaid
sequenceDiagram
	actor U as User
	participant C as Streamlit Client
	participant A as Auxiliary Service
	participant B as Beatify API

	U->>C: Request summary / top artists / recommendations
	C->>A: GET /analytics/... or /recommendations/user/{id}
	A->>B: Fetch artists/albums/tracks/users/playlists
	B-->>A: JSON payloads
	A->>A: Aggregate, rank, and compute output
	A-->>C: Derived JSON response
	C-->>U: Tables and charts
```

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

Implemented auxiliary service location:

- `API_Client_Auxiliary_service/auxiliary_service`

Main implementation details:

- `service.py`: Flask routes and analytics/recommendation logic.
- `requirements.txt`: dependencies for runtime and linting.
- `README.md`: usage and endpoint descriptions.

Behavior and quality notes:

- Returns proper HTTP status codes if core API is unenviable.
- Uses cross resource relationships for ranking and recommendations.
- Current design can be used by both by UI and direct HTTP requests for exmaple curl, Postman.

---


# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

AI used By Hidayat:

- Claude and Copilot(GPT 5.3)

- Give endpoints to Ai and asked what auxiliary service we can implement here, it suggest some in which I took 3.
- Assisted in refactoring auxiliary service structure.
- Help in improving Streamlit UI made by Heikki.
- Got help in Mermaid diagrams.
- Fix integration issues between client, auxiliary service, and core API.
- In some short fixing of MD files help is taken

AI used by Jalal:
- Get help in fixing the structure of the docs.
- Get help in basic planning of the client UI.
- Example prompts: "Help me adjust the layout and content of the MD file (file attached)". "Based on the resources of our API, suggest a client UI design that we can build, and also suggest a few tabs, etc., it should have." The conversation was then built on top of it for the planning to figure out the final UX flow of the client UI

AI used by Heikki:

Got help from claude to understand the topic better and to help with some parts of the client coding.


---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client UI, Aux Service|Hidayat Ur Rehman|6 h|
|Client UI Planning and Basic Implementation|Jalal Ghaffar|3 h|
|Overall Docs, Fixing Read Me files, Wiki|Jalal Ghaffar|3 h|
|Coding client, creating new sub repo|Heikki Tolonen|6ish hours| 
|||| 
|||| 