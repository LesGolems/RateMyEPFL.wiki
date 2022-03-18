# Alexandre (Scrum master)


I think that the week was pretty good. Since I worked on view models last week, I could focus on what to do and not how to do it. 

However, I needed to learn more about UI to implement some non-trivial UI features. The rating bar and the floating button were way longer than I thought to implement.

Again, since we dealt with our uncompleted work, it created nasty dependencies between each other tasks. We needed to write code for our parts to work, but with the only purpose to be deleted later (e.g., we were waiting for someone else code).

# Emilien

This week I implemented the Classroom and Courses Repositories. This involved reading a lot documentation on both Firebase and Kotlin asynchronicity. I am happy with my work but I spent too much time trying to implement the most "complex" way with maximum functionality when a simpler and clean solution ended doing the same job.

# Julien
This week I added a small options menu on top of the list of courses and classrooms that filters and sorts the list displayed. It required modifying the Adapters and the layouts a bit by adding filters. The work from last week really helped to understand how the views and adapters are linked, so I read less documentation and it took me less time to implement this feature.

However I lost time trying to create the filters to the ListView of courses but the display did not match the filtering results, so I refactored it into a RecyclerView like for classrooms. This way the UI of the two lists is now uniformed.

# Mathias 

I first refactored our auth package after the TAs gave feedback. The API I coded in the first sprint merged Google Sign-In and Firebase that have nothing to do with each other. So I decided to separate them in two interfaces, one handling Google Sign-in and the other Firebase.

Then I implemented a Splash Screen for the app. The functionnality was pretty fast to code, but I spent time on trying to make the screen look cleaner (i.e adding a logo, cool buttons)

# Nicolas
During the week, I had to first implement two repositories for CourseReview and ClassroomReview. My work was strongly related to Emilien's one, thus we helped each other when one of us was stuck. I had to read much documentation about how to interact to the database and how to manage it asynchronously. I tried first to send Json object to it but it didn't work and made me lose much time, so I finally chose to create HashMap of classes my self which firebase can handle perfectly. 
Then I had to substitute the fake databases with the new repositories and to convert different Lists into LiveData.
I am really happy of the work we did during the week, it is way cleaner and better structured.

# Souleyman
This week I first refactored the models, because many classes are functionally the same, but had different names and methods, and the overall architecture was a bit messy. 
I made sure not to break compatibility with the already existing code, while also pulling up common parameters and making the data classes compatible with the database layout.
I made the items fully serializable, and fully testable, as some tests were previously missing.
There is still a lot to do refactoring-wise but it's starting to take a good shape.

On the database side, I wrote a new script to retrieve all rooms of EPFL from an online interactive map. 
It's still a very poorly optimized script because I don't know hot to effectively make use of multithreading with Python; and I spent a lot of time learning about the selenium library that I needed to use. Because of that, it took me more time than expected.

The database rooms collection is populated now.
I also refactored and fixed small bugs in other utility scripts.

# Overall team

Our communication and teamwork are still on point. We had three meetings, and it helps through the development. However, we really need to reach a point where we can develop independent code. We needed to resolve many conflicts and we spent too much time doing it. For the next sprint, we will focus on the independence of tasks to gain efficiency.

