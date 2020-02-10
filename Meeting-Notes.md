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
