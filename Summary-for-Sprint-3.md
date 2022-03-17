# Alexandre (Scrum master)

# Emilien

# Julien

# Mathias 

I first refactored our auth package after the TAs gave feedback. The API I coded in the first sprint merged Google Sign-In and Firebase that have nothing to do with each other. So I decided to separate them in two interfaces, one handling Google Sign-in and the other Firebase.

Then I implemented a Splash Screen for the app. The functionnality was pretty fast to code, but I spent time on trying to make the screen look cleaner (i.e adding a logo, cool buttons)

# Nicolas

# Souleyman
This week I first refactored a bit the models, because many classes are functionally the same, but had different names and methods, and the overall architecture was a bit messy. 
I made sure not to break compatibility with the already existing code, while also pulling up common parameters and making the data classes compatible with the database layout.
I made the items fully serializable, and fully testable, as some tests were previously missing.
There is still a lot to do refactoring-wise but it's starting to take a good shape.

On the database side, I wrote a new script to retrieve all rooms of EPFL from an online interactive map. 
It's still a very poorly optimized script because I don't know hot to effectively make use of multithreading with Python; and I spent a lot of time learning about the selenium library as I needed to use a browser driver to load javascript and retrieve the data. 

The database rooms collection is populated now.
Because of that, it took me more time than expected.
I also refactored and fixed small bugs in other utility scripts.

# Overall team

