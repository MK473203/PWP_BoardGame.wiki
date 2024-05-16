# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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

As the project code was partially changed multiple times during the course, a complete refactoring sweep would likely improve its efficiency and readability.

Creating a script for updating the documentation automatically would save a lot of time if changes are made of hypermedia controls added.

Currently game logic can only be added/modified by modifying the source code. Because of this the ability to add/delete game types through the API has little use. Game type information could perhaps include certain fields which can be modified to change game logic (code as text or binary, function pointer-like approach, game types as their own APIs/web services etc.).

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

More thorough documentation (in code, system functionality plan documents etc.) and planning. If we had had a more concise plan of the service before starting we cold have saved a decent amount of time. As mentioned above in the future work section we rewrote multiple parts of the project when our plans and their requirements shifted.
Using modular swaggering instead of a large YAML file and a script that would automatically update the docstrings with hypermedia controls. Also writing the docstrings right after a function was made instead of at the end for all of them. This would have allowed for clearer code for sharing between the four of us and if we made a better plan as mentioned above we wouldn't need to adjust or rewrite the docstrings either.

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

As the project grew, it was occasionally difficult to remember the specific functionality of each component, such as input/output templates. This problem was pronounced at times when the documentation was outdated. We attempted to use modular swaggering to document our project, but we couldn't manage to make it work. It only documented a single function automatically and could not read the rest of the docstrings for some reason. Instead we ended up manually pulling the response structures from each URL one at a time where hypermedia was used and the rest was written by hand.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

Hands-on exercises like the cheese maze and certification waiting are fun and informative. These should definitely be kept and possibly more added.

There should be more incentive to read the extra chapters after exercises, or they should be more visible from within the exercises. Maybe the extra chapters could be included into the main chapter at the end under a large title of "optional reading material". It would lower the bar for starting to read it from a few clicks to none.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing|Markus Komulainen|1 hour| 
|Writing|Mikael Marin|1 hour| 
|Writing|Antti Korpi|1 hour| 
|Writing|Waltteri Rasila|1 hour| 
|||| 
