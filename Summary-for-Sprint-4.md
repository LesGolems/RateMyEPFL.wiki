# Alexandre 

I focused on the navigation part of the application, which gives a better user experience. My main trouble was to refactor activities into fragments, and my task was way bigger than I expected. I also realized later that I could use a Navigation Graph (not so easy at first sight), and I will implement it during the next sprint.

I feel that my week ended well despite my load of work. I started my PR earlier than usual (on Wednesday). It allowed me to anticipate some code climate issues and team remarks.

My main issue was to test Hilt inject fragments (that are not supported by any library). I think that the function I provide will be useful for my team for any tests they will write for fragments!

# Emilien

This week, I added the possibility to review restaurants to our app. Thanks to some good refactoring done by our team, this went quite smoothly. My aim this week was to spend not so much time on coding and reading doc but on doing code reviews, which I did much more seriously this time. This helped me get a better understanding of our code and made sure that it was correct. 

# Julien

I first fixed the problem of the list of reviews not refreshing automatically and added a swiping refresh. Then I wrote some tests that were missing and that were lowering the coverage. It took me a while to understand how to click hidden items on the overflow options menu and type queries on the search bar.
Finally I tried to reduce as much as possible the number of duplicated blocks in the classes by adding super-classes and utility methods with genericity.


# Mathias 

I spent the whole week refactoring some parts of the code. I started by unifying all reviews (courses and classrooms) in one global review. Then I merged the adapters for classrooms and courses into a Reviewable Adapter. Finally I also unified all the UI that was different : review lists and review creation. All this refactoring really simplified our codebase and solved several CodeClimate issues.

I also spent some time cleaning Android Lint issues, to make our code cleaner.

# Nicolas

# Souleyman (Scrum master)

I worked on the implementation of user functionalities, first starting with user models and repositories, and then I went on to work on profile activities that would allow a user to modify their profile picture or username.
I'm also currently working on the database to make sure we have enough courses and classes without going overboard like the previous times, as well as setting it up correctly because it is still in trial mode.
However I've been facing many bugs / issues with jacoco and whatnot that slowed me down a lot. 

The UI should be useable by Sunday, and by the end of next week I will try to integrate profiles with reviews, so that the author of the review have their names displayed, as well as their profile picture.

# Overall team
