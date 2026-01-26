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

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *The idea of the Music Web API Beatify is to find music, artists and tracks, save them to your own account and even manage your own playlists. Anyone can join in and browse what Beatify has to offer, but only registered users can save and manage their own favourites. This API in full picture would be a music streaming web service where you could listen and share music, and follow your favourite artists to be first ones to hear their newest work. You could think of it as a indie version of Spotify or YT music. The full API would allow millions of people to stream their absolute favourites.*

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

The API permits users to search for music and artists, stream music, create playlists, like songs, and support artists financially. The API has a log in functionality with two type of accounts; regular users and artists. The database contains a list of artists, albums, songs, playlists, and user information. Artists can manage their music and upload songs to the platform. There is an option for a user to pay an artist for their music. A user has a profile with basic information such as liked songs, created playlists, and a history of recently listened songs.

![diagram](https://github.com/Heiguli/PWP_JHHT/blob/main/Upload/DL1.%20API%20description/Beatify_API_Team_JHHT.png)

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *The clients of Beatify would be the users who would try to find more information about the music they are listening to and the artists they are interested in. Services that could be using our Web API would be, for example, a music streaming application for phones, or the Web API could be a source for music reviewers, because Beautify could have review score implemented into it. The platform could also be a way for artists, big and small, to advertise themselves to a broader, bigger audience.*



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: An API that resembles the functionality of the Beatify music API is Spotify's Web API. Spotify's API provides access to music-related resources such as artists, albums, tracks, users, and playlists. These resources closely match those defined in this project. The API allows clients to retrieve metadata about artists, albums, and tracks, as well as perform authenticated user actions such as creating playlists and adding or removing tracks. The official documentation is available at: https://developer.spotify.com/documentation/web-api

Spotify Web API can be classified as a CRUD-oriented REST API. It exposes resources through well-defined endpoints and uses standard HTTP methods such as GET, POST, and DELETE. For example, a track can be retrieved using a GET request to the /tracks/{id} endpoint. The API does not include hypermedia controls in its responses, as clients are expected to know which endpoints to call in advance. Therefore, it does not qualify as a pure REST or hypermedia-driven API. An example of a third-party client that uses the Spotify Web API is stats.fm. stats.fm is a music statistics and analytics application that provides users with insights into their listening behavior, such as most played tracks, top artists, favorite genres, and listening trends over time. More details on Stats.fm can be found here: https://stats.fm/

---

# Use of AI

---

:pencil2: *We used AI (chat GPT, Gemini) for information and syntax, but we did not use it for writing.*

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Task 1|Heikki|1.5-2h| 
|Task 1|Teemu|1.5-2h|
|Task 1|Hidayat|1.5-2h|
|Task 1|Jalal|1.5-2h|
|||| 