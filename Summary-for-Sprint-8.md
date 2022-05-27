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

For this last sprint, I took the role of a UI designer. I wanted so bad to make the app beautiful because we had great feature but a bad exposure of them. Hence, for the first week I focused of the review parts. I changed the layout of all info fragments (Course, Classroom, Restaurant and Event), which took me quite a long time, and I also changed the looking of the reviews list.

For the second week, I finished the review side of the UI by changing the layout of the AddReviewFragment. I also homogenised the UI (putting the same font everywhere, changing the design of the list of events, change map icons), and I fixed some issues regarding the layouts of info fragments that weren't displayed correclty depending on the size of the screen. Finally, my last job was to change the icon of the app.

I am really proud of my team, I think we did a good job and really put ourselves into this project. I am very happy with the resulting app we came up with. We can maybe fix some small details until next Friday, but for me it is ready for the contest.

# Souleyman
This sprint I kept working on the chat feature, but due to other deadlines in my schedule, I struggled to go at the pace of the rest of the group and had to deal with many conflicts as the main branch was updated very frequently.

I finished the UI updates as it was the main concern of this sprint, and I am also finalizing the chat feature I just need to test it throroughly, I merged my first branch with the UI updates for the app, however I am unable to merge my second branch containing the view logic, and its changes due to aforementioned conflicts, but I still overall finished what I planned to do.

I also fixed a couple of bugs in our res files that would make the build fail.

Overall the sprint went relatively smoothly, I simply wasn't as available as other previous sprints due to my personal workload getting heavy for the end of the semester, but I've still managed to do the majority of what I planned and merged dozen of new UI files to the main branch.

# Overall team

As always, we manage to organize the team very well. We are efficient in our meetings, and we focus on the most valuable feature: the UI of the app. Our designers have done an incredible job, and we are ready to present a beautiful app. This week was quite particular since we did not have mandatory tasks. Suprisingly, we all had some ideas of improvement, and the organization went smooth.
