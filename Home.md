# History of Beyond Tabletop
In 2012 I was frustrated with how tedious paper character sheets were, especially in Pathfinder where you were often adjusting significant character sheet values multiple times per session. The online tools I found at the time were not great and I was comfortable enough in my JavaScript skills that I thought I could put something serviceable together.

The tool was initially built in Knockout.js and a Google-hosted MongoDB database. After running into a couple of major bugs, I refactored to a Python, AngularJS, and Google Realtime API stack. Eventually I moved from Python to Ruby on Rails. Then Google deprecated its free Realtime API, which forced me to switch to Firebase. Finally I dropped the backend entirely when I migrated to Angular. As a result of all of these stack shifts, and due to the fact that I have been learning a lot of these technologies as I went, the codebase is sloppy. Keep in mind before digging into this project that best practices will be few and far between.

## Why I moved to free/open source

In 2016 I moved Beyond Tabletop's character sheet tools to premium products. I made enough revenue to keep the systems online and to justify spending my spare time working on the project. But in early 2019 when rewriting the codebase into Angular, I realized the only reason to keep any backend at all was for emails and payment processing. Getting rid of that functionality would make the site much simpler, and also reduce the overhead of running the site.

The other factor was that I was having less and less time to work on fixing bugs and adding features to Beyond Tabletop. I have gotten dozens of messages from other devs who would like to work on this project, but I can't afford to pay anyone for their service. By making the product free, and moving the code open source, it solves all the problems. I never wanted Beyond Tabletop to be a huge capitalist success, I just needed funds to keep the lights on. Now Beyond Tabletop is back what it was always supposed to be: a way for RPG players to more easily play their games.

# Code overview
If it wasn't already obvious from the History section, I don't really know what I'm doing. Over the next few weeks, I hope to write a brief overview to help devs dive into this codebase.