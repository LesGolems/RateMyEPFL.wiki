# Alexandre 

# Emilien (Scrum Master)

# Julien

# Mathias 

I started the sprint by adding a side bar to the Main Activity, this side bar displays user information (email, username..) and is used to navigate to the timetable or profile. I spent some time trying to make the code generic so that I could reuse it cleanly for Review Activity.

Then I added karma to the users of the app, it's just the difference between likes and dislikes for an user. This part was really easy to implement but I spent so much time trying to make a cool interface to display the karma. I ended up creating a 'golem coin' on GIMP. 

Finally, one of our user stories was to change the grade calculation such that bad reviews (lot of dislikes) don't impact too much the grade. The problem was that our way of calculating grades was using a moving average, so it was impossible to include like ratios in the calculation. So I changed the way we stored grades, by creating a new DB called GradeInfo. This object stores all relevant informations for grade calculation, i.e grades and like ratio. With all the relevant information available, computing the grade is much easie. To conclude, I coded a function that computes the grade taking into account dislikes for reviews : the more negative is the like ratio, the less the review counts in the average grade. 

# Nicolas 

# Souleyman

# Overall team