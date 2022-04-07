# Alexandre 

During the first week, I started by refactoring the repositories and adding builders to the items. I think I needed a clean code to work on, and code climate guided us in the wrong way for our initial refactoring.  

I then worked on the app navigation again and integrated the previous activities inside fragments. The main problem I encountered was with the floating context menu. For some obscure reasons, it does not work together with a ViewPager. I did not finish the replacement yet, and I will focus on it as early as possible next week. It could be great if we manage to complete a whole global feature so that we can focus on what's remaining and not build a puzzle.

I managed to create clean tests that will be easy to refactor and manipulate (in case of). I had to complete my work earlier than usual due to midterms, so I condensate my work at the end of the first week. I think we all managed to write cleaner tests and documentation. 
The first time in a two weeks sprint makes us more productive. We don't have to rush code reviews and pull requests during the three last days of the sprint, and it removes some unnecessary workload. 

# Emilien

For this sprint I implemented occupancy recordings for restaurants in a transactional manner. This involved learning how to use gps sensors, android permissions and firebase transactions. This was very interesting and also ensured that I stayed in good health by making me walk around campus to check that occupancies were updated as expected in the correct locations. 

# Julien (Scrum master)
During the first week I implemented a grid layout that displays images of a classroom. I spent more time than expected finding correct constraints so as to display the images correctly, because they were too big or badly cropped. Then I had to read some documentation on how to add finger gestures detection and how to create them in the tests.

The second week I attached to each review the list of users that liked and the list of users that disliked. I have struggled to find how to correctly pass and update the information through the Adapter/Fragment/ViewModel/Repository/Firebase, and it will still need improvements and a little refactoring in the next weeks. This was not however hard to test thanks to the tests which were previously written for other Fragments.

Finally I also refactored the code of the reviews, both on the model side and the repository side.

# Mathias 

For the first week I refactored the review part of the app to an activity with two fragments : info and review list. We then decided to also transform the review creation to another fragment. All this took way more time than I expected.

For the second week, I implemented the overall grade calculation for reviewable items and also designed the info page. The grade calculation was not that hard, but my first idea had serious concurrency issues so I had to switch to another way of implementation in the middle of the sprint. But at the end, I found a way of avoiding concurrency issues, so I went back to my first idea.

# Nicolas

# Souleyman

During this sprint, I set-up a media repository as well as the storage for pictures and images on firebase which we didn't have before.
I made a user profile and some modifications to the database to handle users and their username, email addresses and profile pictures, we can extend these later. 

However I spent the majority of my time reading documentation because it was the first time I used many tools: Hilt, Kotlin coroutines / suspend functions, Dispatchers, MediaStore and Bitmaps for pictures etc, which made my first week task much longer than I initially thought it would be because I didn't take into account the learning process. 

I also at first tried to extensively test the viewmodel separately which made me lose much time due to a problem with coroutines, I was advised by the rest of the group to do just like them and test the viewmodel through activities and using Hilt.
Overall this is why my first task took much longer than I thought it would, but at the same time I learned a lot and all this time was spent learning, which will help me for the future sprints.

Finally I also worked on the UI, and I also completed my second week tasks faster than expected, mostly due to my 1st week's work.

# Overall team
This first two-weeks sprint went overall great, the teamwork goes more fluid sprint after sprint. Everybody took this new organization seriously and worked on their tasks regularly without taking the first week off.

From the implementation point of view, we decided to focus more on adding features and take less time thinking about having a perfect code at each sprint. In the next sprints we will try to less rack our brains trying to have a perfect refactor or to change the way data is retrieved or stored in the database, because it does not change the behavior of the application.
