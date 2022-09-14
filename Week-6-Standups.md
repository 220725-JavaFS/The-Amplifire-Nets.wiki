### Monday 8/29
* Rashad Ricketts: What I learned from this project is using reflection, dealing with testing, etc. How I plan to prepare for the next project it by starting early and doing more research on topics I struggle with earlier.
* Carlos Cusiter: From this project I learned how to use the Java Reflections API and Java Servlets. What I though was challenging about the project was the configurations of the ORM, and actually importing that into our servlets project. Working with the Reflections API was one of the first times I've really had to dig deep into how to use a set of tools that I was very unfamiliar with. If I were to do this project again. I would have tried to go with a more OOP based approach and define table and column object to fit what I needed to save the the database. 
* Reginald Curtis: Learning how to use Reflection and JUnit mocking for the project gave good insite on how the backend works. My biggest
issue was trying to figure out how the ORM needed to be structured and the best way to resolve this issue for future projects is to better discuss
issues with others.
* Kyle: I learned a lot about configuring Jenkins jobs, and the workflow for building a war on the server side. There is a need to build all the dependencies first (duh) before you build the war. I learned to set up web hooks and configure basic maven steps in the build process. I also learned a sneaky way to configure environment variables when tomcat is running as a systemd service. In short, **your war will not be able to pick up environment variables you set in the terminal, .bashrc, .bash_profile, etc.** You have to configure a certain file that systemd services will scan as they are started. In the future I'd like to have a smarter way of parsing path parameters, perhaps using OOP principles to create a url/uri object that can do more sophisticated checking.

***

### Wednesday 8/31
* Rashad Ricketts: Yesterday, we took notes on angular and discussed our project 2 requirements. No blockers. Today, I plan on learning more about nodeJS and Angular.
* Carlos Cusiter: Yesterday we talked about how Javascript will be able to be run outside of the browser with node, and how we can use TypeScript to make JS more object safe. No blockers yet, I'm planning on at least building out some basic elements for our project tonight.
* Kyle: I've been reading through Javascript: The Definitive Guide by Flanagan to get a deeper appreciation for some of the nuances of JavaScript since the ES6 release. No blockers so far as we've only been loosely talking about the project and mulling over rough ideas. I plan to continue reading through the book up to the section on asynchronous JavaScript.

***

### Thursday 9/1
* Rashad Ricketts: Yesterday, we obtained a lot of information on using Angular and took notes. No Blockers. Today, I plan on doing more researching on Angular to understand it better.
* Kyle: Yesterday we learned the beginnings of Angular, and it's clear I'll need to consult an external source as a reference as there seems to be many moving parts to an Angular system. Only blocker so far is an overwhelming feeling of not knowing Angular already. I plan to read through the Angular documentation and/or watch a few videos to get a higher level understanding of the overall structure of an Angular setup.
* Reginald: Learned a little on the basic file structure of Angular yesterday, had some blockers while setting up my own but ended up sorting them out. Want to continue looking over Angular today.
***

### Friday 9/2
* Rashad Ricketts: Yesterday, we completed our "todos" demo with angular. No Blockers. This weekend, we plan on starting our project 1 front-end.
* Carlos Cusiter: Finished up our Angular lessons yesterday, no blockers. working on developing a Trello board for our project and gonna aim to have a lot of the front end laid out by the end of our weekend.
* Read through the Angular.io documentationi on various aspects of Angular components. Had some blockers understanding Observable/Observers patterns with RxJS, but I'm getting it down. Tried to use one of the proposed APIs for some testing and found it difficult to use. 
* Finished looking over the notes from the week trying to get an understanding of HttpClient and Observables. No blockers. I plan on reading up on the RxJS site's documentation to get a better understanding of the pub/sub pattern and observables/subscribers.