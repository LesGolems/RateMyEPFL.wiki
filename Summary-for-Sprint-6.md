# Alexandre 

I'm currently working on a smooth display for displayed lists. To do so, I mainly focused on the repository this week. I needed to add features to load data efficiently (i.e., take the Firebase quotas into account). I managed it through caching and query limitations. We should be able to add the whole list of items by the end of the sprint. I made intensive use of Decorator and delegation to provide an easy-to-use API.
 
The Firebase Query API is difficult to use (and to understand), and I struggled with it.  I tried to provide a cleaner API for our project goals. I hope it will help my teammates. 

I made several design choices that took me more time than expected. In particular, our previous API was leaky, i.e., it allowed the user to manipulate whatever he wanted inside the collection. The use of inheritance with our first refactor was inconvenient. It forces the subclasses to implement undesired methods. To circumvent this problem, I used a "has a" relationship instead, which allows me to expose a unique API for each repository. Kotlin delegation appears to be useful in this case.

For logistic reasons, we decided not to merge my PR this week. As it brings many modifications to the repository (but still preserves the former API for compatibility) and no new features, for now (it prepares the underlying structure for implementing new ones), it was our least merging priority. In particular, it requires changing the format of some entities in the database. Because we finished merging other branches on Thursday, I find it way too risky to deploy those modifications right before our demo. 


# Emilien
During the first week, I added a visual occupancy metric which shows up on each restaurant tab, ranging from clear to busy. I had to customize the style of the rating bar to have it show people instead of stars. During the second week, I added a timetable feature. This took a lot of time and involved understanding ViewPagers and FrameLayouts. This was definitely one of the heavier sprints for me in terms of workload. I've had time to finish the timetable itself and I am very satisfied with the results and I will write the tests and fix some bugs for it during the next sprint.

# Julien
For the first week I removed some check warnings that were indicated by the CI, then I linked the list of photos for each room to the Firebase Storage. 

For the second week I added the functionality that users can upload photos of rooms from their gallery or their camera. The first use case was less difficult to implement since it was already used in the previous Sprint for the user profile picture.
However I spent a lot of time on the second case finding a correct way to use the phone camera and retrieve the image file from it. I first used the CameraX library but then I found a simpler but deprecated version that uses intents.

I encountered a difficulty when testing this feature on a real phone. Indeed the photos taken were too big (around 50 MB), whereas the limit we had put on images we upload to Firebase Storage was 1 MB. I first tried to adapt the tests with new big images but they were incurring too much timeouts, so we decided collectively to remove the size limit on upload and deleting these few tests.

# Mathias 

For the first week, I starting by learning how to use Firebase emulators for Firestore, by reading documentation, then I modified the CI script to make it use the emulators. With the CI using the emulators, repositories tests became possible. So I spent the rest of the week writing tests for all of our repositories classes, which increased the coverage to 89%. 

For the second week, I first wrote tests for the profile picture update in the UserProfile activity. It took me a lot of time to find a way of giving a fake response to the intent of opening the gallery. Luckily, I found a website that explained a trick to do this.

Then I wrote tests for ImageStorage, the tests were quick to write but the Firebase storage emulator didn't work. I spent an hour fixing this. It was just an permission problem.

Finally, I wrote a test for the occupancy updates in Main activity. I used Mock Location for this. Again the tests were easy to write but I spent a lot of time trying to make it work on the CI. I needed to allow mock location on the emulator.

With all these new tests, we have 94% of coverage.

# Nicolas (Scrum Master)

For the first week I added base code for events. This consists in a repository for events, a class representing an event and a refactoring of map items to display the events on the map along with the restaurants. I added an interface Displayable that is implemented by items that can be shown on the map (events and restaurants for now). Thanks to this addition, I could display events on the map. I also wrote tests for all that which slightly increased the overall coverage (+0.4% I believe). 

For the second week I worked on the UI of the Event fragment. This fragment displays a list of events in a different way than for the courses, classrooms and restaurants (it will be even more different in the future). Through this fragment, an authentificated user is able to participate in an event if not full yet (by this time, the user is not really recorded as a participant, because it needed quite a lot of refactoring, but only the participation increases, this will be fixed next sprint). Reviews of the events are also accessible through this fragment and on the map by clicking on event markers.
The code for events is now quite elaborated, I will just need to introduce the use of Firebase Storage to dislay the pictures from the database (same thing for the restaurants) and add a transaction on a list of participants to record who is attending an event. 
I wish I could have done that during this sprint but writing writing the base code for event and tests took me more time than I was expecting.

# Souleyman
The first week I didn't manage to do much.
I implemented the anonymous option and the association of users to their reviews so that their profile is displayed next to their reviews, as well as their pictures, and a blank picture if they decide to be anonymous.

However, while all tests pass perfectly on my machine, the CI keeps failing tests, I have issues with views or whatever, it can't click on it, but I made sure nothing hides it in the first place, I removed the exceptions and snackbar, I make sure to close the keyboard after writing, so there really should be nothing hiding the buttons I implemented. 
I don't understand, and I can't even replicate the bugs on my end since the tests that fail on the CI work on my machine, I'm thinking of getting onto another tasks so that I can at least merge something by the end of the sprint.

Edit: Thankfully, today Mathias found a way to fix the bug, I will be able to continue working on the feature, I've also learned a bit about what seems to be common UI errors and various ways to handle them.

For the second week I finished implementing all of my personalized profiles features and started working on refactoring because there are a lot duplicates, but right in the middle of it I had to rethink the design due to Alexandre's changes, so I reverted these on my machine and for now I just added more specific exception handling and working on addreview duplicate code.

I did what the assistants told me to and made more fine grained tasks, this helped me out a lot in the management of my time.

# Overall team

This is the second two-week sprint and it still goes great. We don't have any problem with merging anymore. The only problems we can encounter are regarding tests that sometimes pass on our machine but not on the CI, but we manage to fix that everytime. 
We are all even more autonomous, and as we don't have problems with merging anymore, we do not need to have extra meetings with the entire team to fix merge issues as we had to do in the past. However, when someone struggles to understand the code written by another team member, we also meet but in smaller groups (2 or 3 members).

Regarding the full-team meetings, we had one for checking that the first week went well for everyone. We had another meeting on the second week to checl that everyone was doing good and to fix potential issues. Finally, we had a third meeting on Thursday to organize the next sprint and assign tasks to each of us.

From the implementation point of view, we improved very much the code coverage and we had new cool features that make a better use of the sensors (mainly the camera).
