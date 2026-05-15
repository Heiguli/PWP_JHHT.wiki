# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



:pencil2: Heikki Tolonen, student id: Y58150609

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2: In my opinion we left out quite a few things out due to the time restrictions we had on the deadlines. We could have implemented, and if we would actually start developing this professionally, we should implement the caching and authentication of the Beatify system. Also the client is done by a premade library which makes the client look visually bland and similar to others using the same library. We would implement the client ourselves and customize it to our liking. We could probably take some UI ideas from big names such as spotify and YT music and implement our client with some similarities to such big music companies. And of course if we would go further, we would actually implement the audio part of the API service, so we would need to implement a way to save audio files (wav/mp3, probably wav to safe memory) and then play that audio file with good enough quality to the user. This would be the next, biggest step and improvement to the API we have been making. 

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: One thing we did wrong, was making the ID of the resources the thing with what we search and query that resource with. IF I remember correctly, it gave some possible security issues and it was not how API searching is actually done professionally. We should have implemented a seperate attribute, UUID, in each resource database. This could have been better used for querying search results in the API. We did not implement UUID attribute to each resource, since we noticed the issue around halfway throught the project, and adding a new UUID resource would have made A LOT of new work since tests and other things would have needed to be refined and changed. And all of these could have added new bugs and problems which would have of course needed to be fixed. 

Another thing we could have done better, was the client. It was done via premaid library, streamlit, which was quite bland and boring way to do the client, even though it was fast. If we had more time, we would have done the client ourselves and customized it to our liking. 
 

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: Making the databases was the easiest part of the project in my opinion. It was small, compact and quite copy paste because each resource had similar code. It was also taught quite well in the lovelace material which made it easier. The hardest part was probably the deployment of the API due to doing it via a third party service, oracle cloud. A lot of issues and troubleshooting to finally get it to work, since I did not know a lot about deployments, servers, etc.. I needed to learn a lot of basic deployment stuff it while doing it. And it was of course not taught in lovelace, how to deploy via oracle cloud, which made the deployment more difficult. 

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>


</bloquote>

</details>

---

:pencil2: Personally, I was not the biggest fan of how deployment sections resources were accessed and how they were used. I get that they are resources and they should not be missused, but in the case of students learning how to use such resources and deploy API's via them, it can make students steer away from using said resources in the fear of accidentally missusing them and getting sanctions from the university. Other than that, the course was brilliantly done and each lovelace section was good at explaing what is the idea of each section and what the student should be learning from each section. 

---

# Use of AI

**AI is forbidden in this section**
