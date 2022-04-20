# Alexandre 

# Emilien

# Julien

# Mathias 

For the first week, I starting by learning how to use Firebase emulators for Firestore, by reading documentation, then I modified the CI script to make it use the emulators. With the CI using the emulators, repositories tests became possible. So I spent the rest of the week writing tests for all of our repositories classes, which increased the coverage to 89%. 

For the second week, I first wrote tests for the profile picture update in the UserProfile activity. It took me a lot of time to find a way of giving a fake response to the intent of opening the gallery. Luckily, I found a website that explained a trick to do this.

Then I wrote tests for ImageStorage, the tests were quick to write but the Firebase storage emulator didn't work. I spent an hour fixing this. It was just an permission problem.

Finally, I wrote a test for the occupancy updates in Main activity. I used Mock Location for this. Again the tests were easy to write but I spent a lot of time trying to make it work on the CI. I needed to allow mock location on the emulator.

With all these new tests, we have 94% of coverage.

# Nicolas (Scrum Master)

# Souleyman

# Overall team
