Welcome to the Score-Keeping-App-IOS wiki!
Design Document
# I DONT KNOW
[1-2 sentence description of the app]
 This app will help manage and keep score of many types of games.  It will be able to store multiple peoples scores and will have a score history.  Other features like randomly choosing a player and a count down timer will be included to make it more accepting of all types of games.
​
## Audience
[Who cares/uses it? why?]
I think mainly families and friends will use this app because those are the groups that compete in a lot of things. Games that are played by families and friends like trivia would be perfect for this.  Also mini-tournaments that siblings or friends have over long periods of time would need this to keep track and see who is on top.  
​
## Experience
A user opens the app... [complete this thought]
...and will add a new game and everyone who is playing.  These players will be listed out in a table view and users will have the ability to do things such as add 1 point to a players score which will be displayed next to them.  Also other features that will be accessible through a tab bar view controller
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
User Score History Core Data Model
name: String
score: Int
Date in which user obtained the score: Date

​
## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
UserTableViewCell which will contain a user and their current score.  

​
## Controllers
[What controllers will we need? What will they do?]
UITabBarController to switch between different features or tools needed for a specific game.
User/userScore TableViewController to display each player and their score
ScoreHistoryTableViewController to house each player's previous scores.(Users will have option to save scores or not.)

​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
CoreData
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- task 1 - Complete UI and all design, implement tabbar view controller - 2 day
- task 2 - Add feature where users get to create a new game and add players - 2 days
- task 3 - implement core data to save all the scores of previous players -  1 day
- [...]
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- task 1 - Add countdown feature, buzzer feature - 2 days
- task 2 - Add other features that I think of - 1 day
- task 3 - Extra time for hiccups - 2 days
- [...]
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1 - Finish any feature that needs to be finished - 1 day
- task 2 - Fix bugs and make app run smoothly.  User test - 2 days
- task 3 - Submit to appstore. - 1 day
- [...]