# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *Artist Table:*
The artist table represents the artist resource in Beatify, and the model represents the brief about a singer's album relations.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|primary_key=True|ID of the artist|Auto incremented to keep unique|Primary key| 
|name|String|nullable=False, unique=True|Name of the artist|Unique|None| 
|albums|Relationship|cascade="all, delete"|List of albums by this artist|back_populates="artist"|Relationship with Album| 

:pencil2: *Album Table:*
The album model gives more details into a album belonging to a singer defined via the artist model. It also tells about the tracks belonging to an album.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|primary_key=True|ID of the album|Auto increments to keep unique|Primary key| 
|name|String|nullable=False|Name of the album|Not unique|None| 
|artist_id|Integer|nullable=False, ForeignKey(artist.id, ondelete="CASCADE")|ID of the artist of the album||Foreign key, relationship with Artist| 
|artist|Relationship|uselist=False|Artist of this album|back_populates="albums"|Relationship between Album and Artist|
|tracks|Relationship|cascade="all, delete"|Tracks of this album|back_populates="album"|Relationship between Track and Album|

:pencil2: *Track Table:*
Track table/model delves more into the songs and their details, and which artist these songs belong to, and their respective albums.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|primary_key=True|ID of the track|Auto incremented|Primary Key| 
|name|String|nullable=False, unique=True|Name of the track||None|
|length|Integer|nullable=False|The length of the track in seconds||None| 
|album_id|Integer|nullable=False, ForeignKey(album.id)|Which album the track belongs to||Foreign key, relationship with Album|
|album|Relationship||Album of this track|back_populates="tracks"|Relationship between Track and Album|
|playlists|Relationship||This track is in these playlists|secondary=playlists_table, back_populates="tracks"|Relationship between Track and Playlist|

:pencil2: *User Table:*
The user model defines an end-user of Beatify and their playlists, defined by them. 
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|primary_key=True|ID of the user|Incremented automatically|None| 
|name|String|nullable=False, unique=True|Name of the user||None| 
|playlists|Relationship|cascade="all, delete"|This user has these playlists saved|secondary=playlists_users_table, back_populates="users"|Relationship between User and Playlist|

:pencil2: *Playlist Table:*
The playlist model defines different songs added to playlists defined by end-users. This table relates different models together.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|primary_key=True|ID of the playlist|Automatically incremented|None| 
|name|String|nullable=False|Name of the playlist||None| 
|description|String|nullable=True|Description of the playlist|Not needed|None| 
|users|Relationship||This playlist is saved by these users|secondary=playlists_users_table, back_populates="playlists"|Relationship between Playlist and User|
|tracks|Relationship|cascade="all, delete"|These tracks are on this playlist|secondary=playlists_table, back_populates="playlists"|Relationship between Playlist and Track|

:pencil2: *Diagram of the relations:*

![](https://github.com/Heiguli/PWP_JHHT/blob/main/Upload/DL1.%20API%20description/diagramOfrelations.jpg)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---
AI (chatgpt) was used for information questions relation databases or wiki report outline.

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Code|Heikki Tolonen|4 hours|
|Wiki|Heikki Tolonen|4 hours|  
|Wiki|Jalal Ghaffar|45 minutes| 
