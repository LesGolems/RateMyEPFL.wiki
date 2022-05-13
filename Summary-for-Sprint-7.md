# Alexandre 

During this sprint, I finished my initial task from last week, namely implementing a loading from the database. I did not face any difficulty except for the time it took. In the meantime, I created an offline mode of the app by loading default data when the user opens it. If an Internet connection is available, it will be replaced automatically by the real data. Otherwise, the user can still experiment with our beautiful UI and prepare a review :)



# Emilien (Scrum Master)

This was a heavier sprint for me. As asked in the previous' week, I decomposed larger tasks into multiple smaller tasks. 
During this week, I fixed some bugs, wrote some tests for the timetable, which I implemented last week, and made it so an user may add a class to his timetable from our app. All of those tasks were quite different from each other, which was very interesting but also time consuming. I had to stop after reaching 16 work hours and so I have a few features left for the timetable.
For the remaining sprint, I would like to improve a little bit more the timetable and change the looks of our app to make it more eye appealing.

# Julien
During the first week I began by fixing a couple of bugs with the camera. I also factored out the parts of the code that use permissions into utility class and methods, which gives one simplified and more reusable way to handle permission requests and results.

The second week was more loaded, I implemented the feature to record and measure the noise of a room. The majority of the time spent on this focused on implementing the measure itself, which takes place in a loop until the user stops the recording. I had to put this loop in a new thread to not saturate the main thread and let the user click on the button to stop recording at any time while measuring. 
The second part of this feature related to the upload and fetch the measure to/from Firebase and display it on the room information. The work of Mathias on the GradeInfo repository greatly helped me because the repository I created relies on the same idea. It also saved me a lot of time for writing the tests.
The main problem with my implementation is that it is not very scalable. Every phone has a different microphone system so the amplitudes measured vary a lot. I thus adapted the formula for computing the decibels to fit to Emilien’s phone.

# Mathias 

I started the sprint by adding a side bar to the Main Activity, this side bar displays user information (email, username..) and is used to navigate to the timetable or profile. I spent some time trying to make the code generic so that I could reuse it cleanly for Review Activity.

Then I added karma to the users of the app, it's just the difference between likes and dislikes for an user. This part was really easy to implement but I spent so much time trying to make a cool interface to display the karma. I ended up creating a 'golem coin' on GIMP. 

Finally, one of our user stories was to change the grade calculation such that bad reviews (lot of dislikes) don't impact too much the grade. The problem was that our way of calculating grades was using a moving average, so it was impossible to include like ratios in the calculation. So I changed the way we stored grades, by creating a new DB called GradeInfo. This object stores all relevant informations for grade calculation, i.e grades and like ratio. With all the relevant information available, computing the grade is easy. To conclude, I coded a function that computes the grade taking into account dislikes for reviews : the more negative is the like ratio, the less the review counts in the average grade. 

# Nicolas 

During this sprint, I first made the registration to events working fine. This included saving the ids of the participants and make registration atomic. 
I had a concurrency problem that I managed to fix by putting the most of the registration logic in the transaction directly.
Then, I tried to learn how to make animations and logos for our app. It took me quite a long time, but as it was way longer to actually produce it, I decided to postpone this task for the next sprint and focus on the event first.

Thus, I implemented a new activity that allows a connected user to add his own event. I also had to save the id of the creator of an event in case he wants to edit it. So now the creator of an event can edit his event. I really enjoyed working on the UI for this new activity. 
For the next sprint, I will try to add notifications when an event is created or when an event is modified. 

# Souleyman

The start of this sprint was rough for me, I tried to do too much all at once. I had to back down for a bit and spend more time reading firebase documentations. I made a lot of nice discoveries for the maintainability of the code, namely a better way to represent our data using annotations provided by firebase, because for now we mostly use serializers and custom methods which make the code very heavy to read because they're very repetitive, whereas my solution makes the code much more concise and clean.

I also worked on the schema for the design of a real time messaging system, and started implementing it. I finished building the models for channels, threads and messages, and I'm currently working on the UI and a contact system, despite a bad sprint start I managed to make a lot of good discoveries with what we can do using firebase, such as using snapshotlisteners for real-time updates of our data, which is also better than how we're currently handling live remote data.

# Overall team
As per each sprint now, we have great coordination and we are efficient in our meetings. We have reached a point in our application where all the major functionalities are already implemented and we mostly add "fun" features which make our app special. In terms of code coverage, we cover almost all of our code which is very satisfying. Sprints are also much less stressful as we don't have so many merge conflicts and everyone is used to the format and completes his tasks successfully.