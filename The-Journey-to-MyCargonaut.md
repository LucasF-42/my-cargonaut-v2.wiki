# MyCargonaut
![MyCargonaut](https://imgur.com/SXr5BiR.png)
## Before we start
MyCargonaut was created in tandem with the THM computer science lecture 'Konzepte moderner Softwareentwicklung' as the big project of the semester 2020/2021; so this is neither a hobby nor commercial project. Also the time frame for development was rather short and essentially all current features were supposed to be implemented between December 23rd 2020 and January 12th 2021. Any further development here was essentially done for documentation, bug fixing and further testing purposes.

An interesting note here is that the lecturers attempted to play a 'customer' and purposely played dumb, leaving us to 'realistic' circumstances.

## The Beginning
Before we could start with MyCargonaut, we were tasked to organize ourselves in groups of four. This proved to become an issue since all other groups were unwilling to split up or reorganize themselves to groups of four. Either way just as with the previous projects of this class, the group of [@JannikWinter](https://github.com/JannikWinter), [@LucasF-42](https://github.com/LucasF-42) & [@Wengrzinek](https://github.com/Wengrzinek) organized themselves. Unfortunately, right after the planning phase was over, **we were reduced to two** due to [@JannikWinter](https://github.com/JannikWinter) suddenly disappearing after a period of illness.

We consulted with the lecturers of the class and they were generally okay with us delivering less than the other groups of three, four or five. 

## The Journey to MyCargonaut
### Domain-Model
We were expected to deliver a domain model & mockups/wire frames before we could start with actually working on the project. [@Wengrzinek](https://github.com/Wengrzinek) took the project lead and the three developers organized themselves to create the domain model together.

![Domain model](https://imgur.com/XCIYqg0.png)

### Wire frames
We were still expected to create some wire frames before we could get the approval of the lecturer. [@JannikWinter](https://github.com/JannikWinter) created the main basis for all wire frames and both [@LucasF-42](https://github.com/LucasF-42) & [@Wengrzinek](https://github.com/Wengrzinek) created their part of the whole set of wire frames. While the main basis of the wire frames were set, there are major differences between different creators.

[Link to an album containing all wire frames](https://imgur.com/a/RULhYK7)

Just prior the the meeting with the lecturer, [@JannikWinter](https://github.com/JannikWinter) reported in as sick and [@LucasF-42](https://github.com/LucasF-42) & [@Wengrzinek](https://github.com/Wengrzinek) had the customer meeting. [@JannikWinter](https://github.com/JannikWinter) did not reappear nor contact the rest of the team ever since. The lecturer was happy with domain model, wire frame and in general with our plan to engage this project.

### Mockups

For the intermediate period in the last week of 2020, [@Wengrzinek](https://github.com/Wengrzinek) decided to create some mock ups and essentially the
basis for the later JTE templates. These can be found in both `./app/src/main/ressources/oldhtmls/` as well as `./mockups/`.

### The Main Project
The customer meeting was on December 23rd 2020 and the team decided to continue their work on January 2nd 2021. On January 2nd, [@JannikWinter](https://github.com/JannikWinter) was nowhere to be found and was unreachable, up until now. After wasting several days on attempting to contact [@JannikWinter](https://github.com/JannikWinter), the remaining team decided to inform the lecturers and went on to work on their own.

[@Wengrzinek](https://github.com/Wengrzinek) remained project lead and has already started already mentioned .html mockups for a few days, before integrating them into [JTE](https://github.com/casid/jte) templates.

[@LucasF-42](https://github.com/LucasF-42) was working hard to get the backend running, concentrating especially on [JTE](https://github.com/casid/jte) and [Javalin](https://github.com/tipsy/javalin).

### Main Bulk of the work
While prototyping/development efforts were started at the beginning of January, the main bulk of the code was written within the last 2-3 days until the deadline (13.01.2021) due to other classes getting tight deadlines for around the same time. While [@Wengrzinek](https://github.com/Wengrzinek) attempted to keep everything organized and the project scope on topic. [@LucasF-42](https://github.com/LucasF-42) coded the main part of the backend, with [@Wengrzinek](https://github.com/Wengrzinek) helping in the process during hour long video conferences. The final version was finished mere hours before the deadline was met, with major bugfixes made by [@LucasF-42](https://github.com/LucasF-42) on short notice.

Main challenges were the [JTE](https://github.com/casid/jte) communication with HTTP, as well as the size of the entire project; MyCargonaut has over 12,500 lines of code. This may seem odd for what it does, but working with Java, JavaScript, HTML and all in tandem with Javalin and JTE made the entire project verbose and bloated, yet technically interesting. Another reason for the large amount of code lines was, that a lot of processes had to be written in boilerplate code.

The team presented their 'product' well and the customer was satisfied with what we created in a short time and very limited manpower.  All documentation for this and other projects were to be finished until February 19th 2021.

### Clean-Up
In the following weeks, [@LucasF-42](https://github.com/LucasF-42) & [@Wengrzinek](https://github.com/Wengrzinek) curated this and the other projects of this class. [@LucasF-42](https://github.com/LucasF-42) spends several days on porting MyCargonaut onto [Heroku](https://kms-mycargonaut.herokuapp.com/), whose results can be found on [this](https://github.com/LucasF-42/my-cargonaut-v2/tree/herokuDeploy) branch. [@Wengrzinek](https://github.com/Wengrzinek) worked on the main documentation (Wiki, README.md, et cetera.) and continued to be the project lead and keeping the scope on target.

Furthermore, new CI/CL tools were added to the repository (Mockito, Sonarcloud) and test coverage was expanded by both [@LucasF-42](https://github.com/LucasF-42) as well as [@Wengrzinek](https://github.com/Wengrzinek), even though it stayed far below expectations.
