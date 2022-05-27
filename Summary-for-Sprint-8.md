# Alexandre (Scrum Master)

During this sprint, I focused on the loading of the data. I manage to load the whole dataset of courses, and I replace the database conversion with kotlin serialization. On the other hand, I implemented the loading animation for images and lists. Since it is a huge feature, I only merged half of what I did, and the rest should be merged by the end of the week. In particular, this feature moves the logic of catching the error in the view part, and not in the model part as it was previously.

# Emilien

This week I did not have so many tasks to do, since we didn't want to add new features, and they were all UI related. I was free to spend a lot of time to try different things out and see what looked the best. I was responsible for unifying the colors in the app, creating the new splash screen, and adding some grades directly in the reviewable list. The code was really straightforward and most of the time was spent on the internet looking for backgrounds, ideas and on gimp to adapt them to our app. 

# Julien

This sprint, my task was to enrich the home page with a feed of subjects, that are inspired from Reddit posts. This was definitely my most intense sprint in terms of work. As I added new models to reflect the addition of the subjects/comments, I had first to re-use most of the code from the reviews and move it to a super-class to avoid duplication. Some issues appeared when implementing the serialization of the new classes added, as the ID kept recalculating when the reviews/subjects/comments were fetched. 

I also added a podium of the best karma users, which was originally at the top of the home page but which we moved to a separate view after discussing it with the group.

I finally finished the sprint by a little improvement of the UI, that displays an indication to the user whenever a list of reviews/subjects/comments/photos is empty.

# Mathias 

I started the sprint by adding a simple admin feature that allows to delete reviews from the app. This can be used to remove troll reviews. 

Then I spent a lot of time working on Timetable, I fixed some navigation bugs and I completed the feature that allows users to add courses to their timetable. The UI took me most of the time, I wanted to make something clean.

I worked on fragments and viewmodels more specifically, and included a temporary change requested in the code review: I moved the channel from model to database, but in the last week of SDP I will refactor it to have a clear separation of duty between data models and the repository.

After discussing with the team, we decided that the navigation for the review part of the app should be tabs instead of a bottom navigation, I was responsible to refactor that part. It took me more time that I predicted as I faced several annoying bugs when testing.

To end the sprint, I worked on improving the audio record UI and finally helped Julien for some tests in his branch.

# Nicolas

# Souleyman
This sprint I kept working on the chat feature, but due to other deadlines in my schedule, I struggled to go at the pace of the rest of the group so I couldn't merge and spent half of my time trying to resolve conflict as the main branch kept getting updated before I could merge.

I finished the UI and I am also finalizing the chat feature, however I am unable to merge my second brach and its changes due to aforementioned conflicts, but I still merged the UI updates, as well as the requested changes from the code review.

I also fixed a couple of bugs in our res files that would make the build fail.

Other than that the sprint went relatively smoothly, I simply wasn't as available as other sprints due to my classes workload getting heavy so my second set of tasks isn't quite finished yet, but I've still managed to do the majority of what I planned.

# Overall team

As always, we manage to organize the team very well. We are efficient in our meetings, and we focus on the most valuable feature: the UI of the app. Our designers have done an incredible job, and we are reading to present a beautiful app. This week was quite particular since we did not have mandatory tasks. Suprisingly, we all had some ideas of improvement, and the organization went smooth.
