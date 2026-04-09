# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

- Fixed CI test collection failure by adding missing Flask-RESTful dependency in requirements.txt and updated the workflow test command in python-app.yml to run coverage.
- Fixed Docker runtime issues and aligned ports to 5000 across docker-compose.yml, entrypoint.sh, nginx.conf, supervisord.conf, and Dockerfile.
- Made OpenAPI usable in browser by adding routes for YAML and Swagger UI in api.py, including /Beatify/api/v1/openapi.yaml and /Beatify/api/v1/docs.
- Improved API response readability by pretty-formatting JSON in utils.py, and synced docs in README.md, DEPLOYMENT.md, README.md, and README.md
- Update the folder structure of API.

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*
![](https://github.com/Heiguli/PWP_JHHT/blob/main/Upload/DL1.%20API%20description/diagram_of_deployment_architecture.jpg)
---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: 

Tools used in deployment of Beatify are the following:
Oracle Cloud: We used Oracle cloud for a Virtual Machine. Oracle cloud runs our Virtual machine, which runs our containerized API in some Oracle Clouds server. Image used was Ubuntu 22.04. Oracle Cloud was chosen because it offers a permanent free tier with no time limit. Alternatives: CSC cPouta, AWS EC2, Google Cloud, DigitalOcean.
Docker: We used docker for making containers of our API project. Docker packages the app and all its dependencies into isolated containers, ensuring the app runs the same way regardless of the host environment. We have two containers: beatify-nginx and beatify-app. Alternatives: Podman, LXC.
Docker Compose: We used docker compose to manage multiple dockers working together. Alternatives: Kubernetes, Docker Swarm. 
Nginx: We used Nginx as the web server for incoming traffic and requests on port 5000, serves static files directly from disk, and forwards API requests to Gunicorn via an internal Docker network. Alternatives: Apache.
Supervisor: We used supervisor as a process control system. It monitors Gunicorn inside the beatify-app container and automatically restarts it if it crashed. Alternatives: Apache
Gunicorn: We used gunicorn to be able to use different "flask-workers" at the same time in case of increased traffic to our website. It makes concurrent request working possible. Alternatives: uWSGI, Waitress.


---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI
---

**Hidayat: Using claude** what is the structure of web api? <br>
what are the necessary files for a web api? <br>
Give me a template to render OpenAPI swagger style docs for fast api. <br>
Got help in github action configuration fix. <br>
Help in docker files error

**Heikki: Using claude** Used claude ai to help deployment via oracle cloud, and to understand docker, Nginx, gunicorn and supervisor better. Help in wiki writing.  

---

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| - fix doc .md files, fix the folder structure, add github action to run test coverage, added docker configuration, added route for openapi file to view it as a swagger doc |Hidayat Ur Rehman | Approx 5 hours | 
|Added openapi.yaml |Jalal Ghaffar | 30 minutes | 
|Deployment via oracle cloud and wiki|Heikki|6 hours| 
|Updated old code to conform with python style guide|Teemu|30 minutes| 
