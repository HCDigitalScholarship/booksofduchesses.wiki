**Meeting - 2/25/2021 - Andy, Sarah, Kappie, Freddie, Caesar**

* Since Sarah is likely to not be at Haverford next year we decided that it should be a top priority to shift the project to be independent of Haverford and owned by Kappie
* Andy and Freddie worked with Kappie to set up a Digital Ocean account ($5 a month) and to add Andy as a user so that he can create accounts for Freddie and Caesar and they can begin the transfer process
* Andy indicated that this can be an opportunity to make the transfer in a meaningful way - tidy things up, make sure things are unlikely to break, make sure systems are updated- an opportunity to create a tidy and updated version that can be transferred to a new home and which Kappie and Sarah will have full ownership of
* Once this has happen we will set up some training sessions so that Kappie and Sarah know how to do things like restart the server 
* Sarah and Kappie will also work to create full documentation for the project (after getting in touch with Laura Morreale to understand what this means)  

**Meeting - 10/29/2021 - Andy, Sarah, & Kappie**

Andy offered some context for why we want to shift to a new website platform
* Currently he is trying to make DS projects more sustainable - make projects more accessible to new student workers and not totally dependent on one person - at the moment BoD is very complex with lots of plug-ins and many places where things can go wrong - it is also dependent on the server not crashing and needing to be rebooted - creating a static version of the site would simplify things - the Django interface for inputting data would stay the same with the exception of a new "Build" button which we would use when we wanted newly entered data to be added to the site

Discussed Design features for new website platform
* In general we like the way the current Books of Duchesses looks and works - since it was made bespoke for us it is very intuitive and does the things we want it to do - focusing on translating many of the features we like over to the new platform would be great
* We would love there to be a navigation bar at the top when the site is on a computer and the "hamburger" menu when it is on a phone
* We want a website that is relatively simple and clean - no unnecessary motion - motion makes it feel more like a retail website than a research website
* Of the Bootstrap templates we like [Amoeba design](https://bootstrapmade.com/demo/Amoeba/) - it is clean and not too flashy - we like the idea of having the title of the project and basic about, Map, highlights, FAQ, Team, and Contact us on the main page but think that other features such as the Teach, Browse, Bibliography etc. might be better as separate pages 
* We like many aspects of the Mapping Eastern Europe site - https://mappingeasterneurope.princeton.edu/
* Andy and Caesar will start working on the new platform and let us know how it is going

Ideas for grants
* Andy suggested looking into a DARIAH-EU grant - https://www.dariah.eu/ - they would likely be interested in the project - Princeton recently joined Dariah so they might be interested as well - Andy is a co-PI on a project with someone at the Princeton Center for Digital Humanities
* Kappie and Sarah to talk about the possibility of bringing on a 3rd collaborator who has permanent institutional affiliation and would thus allow us to access grants such as NEH grants
* Sarah to talk with Rich about funding ideas and potential collaborators

Other
* Add a few clarifying details to the Submit a Book form- Example: asterix to explain what we mean by Shelfmark 
* Add a feature that sends Booksofduchesses@gmail an email notification when a book is added 


**Meeting - 9/14/2021** - Andy, Sarah, & Kappie

Discussed Existing Issues (high priority) (labeled in Github as “Fall 2021”)
* Teaching Tab (Github Issue #120)
* Front-end display issues (Github Issue #137) (Condensed and closed Issues 113, 115, and 135)
* Adjustments to Bibliography Tab (Issue #111)
* Andy will talk with Freddie about mentoring Caesar, one of the new DS student researchers, to work on these

Discussed goals for the Fall
* Once the above issues are fixed we can turn to creating a stable version of the website - this would improve the speed, allow us to make some stylistic updates, and it would allow us to make the data accessible to users in an easily downloadable csv file (though Kappie requested that "Notes" from the backend not be included in the data dump)
* When creating the new version of the website we can also add a "Data" tab to the website that offers instructions for how the data can be downloaded and some suggested programs that users might be interested in inputting data into
* New version of the website could also include a “Woman Book Owner of the Month” that auto-displays on the homepage to ease users in  

Scheduled next meeting for Friday October 22nd at 1pm EST    

**Meeting - 4/21/2021 - Andy, Freddie, Sarah, & Kappie**
* Bibliography - Freddie has begun work on the Bibliography Tab and Bibliography specificity request - remaining to be done: add a filter to bibliography tab on the front end to prevent multiple instances of the same source; book pages not currently displaying page numbers; is it possible to get the source field to auto-populate within the bibliography model? (if not that's ok, we will just copy and paste) 
* Parent Text - not showing on the front end 
* Suggest Page - Thanks for adding the "Become a Guest Editor" button - clarified that the info from the other forms is going directly into the models but is left as "not reviewed." Freddie to doublecheck that this is the case for both the book and owner form 
* Double Scroll problem on the map - determined that this is not a huge issue - users will get used to it - one possible (and easy?) solution might me to move the search bar over to the right hand side to reduce chance of double scrolling 
* Long Lag time on site - plan will be to eventually migrate the site so the data is loaded into the browser and the site is not dependent on the database - Andy has started writing code for this for the Mapping Eastern Europe Project (https://mappingeasterneurope.princeton.edu/) and will work on implementing this for Books of Duchesses when he can 
* Documentation and Transferability of the project - At some point Kappie or Sarah will move to a new institution and/or Freddie will graduate or move to a new project - so it makes sense to make sure the project is well-documented and transferable - in terms of institutional support, Andy confirmed that Haverford can continue to support the project until it has somewhere to go and depending on the new institution can continue supporting it if that makes more sense (though with less priority than if you are a current Haverford faculty) - basically the project will have a home and be safe - the project is based on a virtual machine that can be easily transferring to Kappie and Sarah or to another institution - in terms of Freddie's wonderful work - Freddie has an internship this summer at Audible (Congrats!) which starts at the beginning of June - we talked about making documentation of the project a priority between now and then so that it will be easier for summer students to support the project - though Freddie is happy to consult and will be back working during the school year 
* Paper on Books of Duchesses accepted to the Virtual Book Society Conference July 12-16 - Andy and Sarah to co-present - see [abstract here](https://drive.google.com/file/d/17JqKDVDJkWKrS5OxMKxHlXiOTSR936-A/view?usp=sharing)- we will send the date of the conference and details about attending when the info is available 

**Meeting - 2/24/2021 - Andy, Freddie, Sarah, & Kappie**
* Bibliography Tab on Homepage - an alphabetical source list drawn from the Bibliography model - this will allow uses to see a list of all of sources used to support research in the database - consider serving data in a form that Zotero can consume  
* Bibliography Specificity - after a lengthy discussion we may have landed on a solution - in the Book model where you currently see "Bibliography" you would instead see "Citation" this would allow you to add a "Citation Event" (a new model) - within this model you would select a item from the bibliography model and then add a page number to a field titled "Page number" - Andy suggested that this might not be a great long term solution
* Parent Text - sounds like proposed solution for this will work will - add a new field in the text model that says “Parent Text” and allows you to select a text from the text model 
* Creating a faster more stable version of the site - Freddie has created a dev server so that when he is adjusting things the site doesn't go down - the other problem is that the MySQL serve crashes periodically - Andy suggested that it might make sense to move to a system where the site is published as a flat HTML as in this example: https://mappingeasterneurope.princeton.edu/
* Making it possible for users to pull data from the project - make this a priority for the near future (adding and API?)
* Network Visualization - another step for the project can be that we start playing with creating some visualizations of reader and textual networks with Palladio - might create a data visualization tab on the website - Andy suggest this as some reading on this subject: https://www.cambridge.org/core/elements/network-turn/CC38F2EA9F51A6D1AFCB7E005218BBE5
* Possible use of Map Warper at some point in the future - see here: http://maps.nypl.org/warper/

**Meeting - 1/4/2021 - Andy, Sarah, & Kappie**
* Bibliography Specificity - within the Book Model we are currently able to select a source from the Bibliography model but this does not allow us to specify a page number or item number and thus does not offer the user a precise citation - I suspect that the change needs to be made in the Book model? Maybe multiple bibliography fields in the book model with an associated space to type in page number or item number? 
* Bibliography Tab on Homepage - basically a source list for the project drawn from the Bibliography model - Andy suggested that we could also introduce filters that would allow users to see associated data and determine things such as what were the most used sources for the project
* Parent Texts for difficult/multi-translation texts - Example: Guillaume de Deguileville's Pilgrimage Trilogy includes three parts which often circulate as separate texts (Le Pèlerinage de la Vie Humaine, Le Pèlerinage de l'Ame and Le Pèlerinage de Jhesucrist) - these subtexts in turn are translated into new versions in different vernaculars such as John Lydgate's English translation of part 2) - Example: Boethius' Consolation of Philosophy circulated in its original Latin version as well as in numerous vernacular translations - Sarah and Kappie to continue thinking about what kinds of relationships this parent-child text system needs to accommodate - Andy will look into existing models for text relationships and consider whether this or a more bespoke approach is preferable
* Guest Accounts - we would like to make the project more open to user-inputted data while also being able to monitor and approve newly inputted data - Andy suggested a Google-authentication option that would allow users to create guest accounts automatically - this plus a note on the website encouraging non-gmail users to email us to set up a guest account sounded good to us - guest accounts would be useful for both academics and students - we can control guest account activities on the backend - that is what they can and cannot change - but will need to look into how we might lock the "yes/no" dropdown box in the Book model that signals to Kappie and I when a book needs review and prevents a book from going live on the site before it has been checked - we also talked about the possibility of introducing some data validation controls to prevent guests users from making messes - Kappie and I will make training videos to guide guest users - Guest accounts is a slightly more long-term goal with the hope of having it working well by the end of the semester 
* John the Fearless - should not have a live page on the frontend of the website - he is throwing an error on the backend of the website - likely because a book associated with him has been deleted - this is a problem that has happened before and that Freddie can probably fix  
* Schedule a follow-up meeting in late February - will have better sense of what students are working on the project then and can hopefully meet with some of these students over Zoom 

**Meeting - 2/10/20 - Andy, Freddie, Sarah & Kappie**
* Freddie has written up a description in the Github Wiki for date entry best practices - worked through a few clarifications - Freddie to potentially add a display feature in the model that would tell the user what date range 14??-1464 would yield - Kappie and Sarah to write a note for the "about" section clarifying that all medieval dates have been converted into dates according to the modern system (dealing with the January-April-ish confusion)
* Freddie is working on a Suggestions page - can be found at booksofduchesses.com/suggest - after discussion we decided that having a required email field and an "are you human?" test would be sufficient for users to enter data - data will go directly into database but will be flagged as "un-reviewed" and will not show up on the front end until switched to "reviewed" - Could Freddie make it so that unreviewed entries show up at the top of the lists so that we see them easily and know to review them? - One other thing - can Text field be changed to a text entry rather than a selection from a list? - Users may be entering a new text or may be uncertain about which text matches their own
* Some next steps for the project - 
* Export Data option - since DH scholars are starting to use the project and we have enough data at this point we are ready to start making data available for export so that users can export and analyze data - Andy and Freddie had some ideas about how to set this up - API or CSV export file
* Family relationships - family trees might be tricky (how to represent 13 children without tree getting big/messy?) but could certainly make it so that the relations display in order of generation - so mother, father, sister, brother, daughter, son etc. 
* Play with Networks - if we export relationship data and import it into Palladio does it result in something useful? Might is become a page on the website? Could this be a classroom exercise? 
* Pedagogy - Sarah to talk with Andy about classroom exercises and schedule a classroom visit for Chaucer, Shakespeare, or both 
* Acknowledging student contributions - one way would be to add a field in the owner model and the book model for a contributor's name - another option would be to have a page listing contributors with a small paragraph next to each describing the specific contributions (maybe a paragraph written by the student) and linking to relevant pages - this could be useful for students building a portfolio for internships/fellowships/jobs
* Writing Scripts to proofread data? Start to think of some things we might want to double-check - Example: are all date ranges logical? 1450-1456 ok but 1456-1450 not ok; Example: are any links broken?  



**Meeting - 11/13/19** - Andy, Freddie, Sarah, & Kappie
Discussed the following topics:
* Date Entry and Chronological ordering - Algorithm that Freddie wrote for dates can be adjusted to deal with how we enter dates as long as we adopt a consistent procedure - Kappie and Sarah to type up this procedure on "Entry Notes" Wiki page - Freddie to look into chronological ordering of owner locations on owner pages and lists of owners on book pages
* Location Entry - continue to drop a Geom pin AND enter place name, city, and country - make sure to do this in the Owner Location model as well
* Map Pop-Up Box - Freddie fixed this problem already! Pop up boxes show a limited number of hits and direct the user to see more via the browse feature at the bottom of the page
* Sarah and Kappie to write up a brief user manual to be placed on the web page - for example - "if you are interested in finding specific texts be sure to tick the Book box" etc. 
* Add a Suggestions page to the website - something to the effect of - would you like to add data to the project? - request an account here or send us an email at booksofduchesses@gmail.com  
* Sarah to talk with Kappie about preparing a list of women for students to work on 
* Sarah to talk with Andy about developing a classroom activity related to the project - perhaps even something that could be used by instructors at other institutions

**Meeting - 9/27** - Andy, Freddie, Sarah, & Kappie
* Sarah and Kappie have now been added to the project on GitHub and can add labels
* Talked through issues related to the Date Book Owned model and how it is communicating with the Owner Model and the Book Model - Freddie explained that this will not cross-populate automatically but can be made slightly easier by adding the name of the Book Owned to the Date Book Owned model - Example NEP 8, Margaret Beaufort, 1509  
* Andy suggested that we could create a custom entry form to make data entry as easy as possible for scholars and students - this would feed into the various models  
* Plan to meet regularly to talk through issues of this kind 
* Andy suggested that if we start linking to enough full texts, word vectors might be a direction the project could go in in the future 
