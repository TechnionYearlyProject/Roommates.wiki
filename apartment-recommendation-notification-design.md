When a user searchs for an apartment he might be an hour too early, his dream apartment might be published only 10 mintus later and he will miss it. To deal with this problem we would like to have a feature of notifing a user when an apartment that would have showed up in his searches joins the apartment pool.<br>
**questions we need to answer for the design:**<br>
1. Q: should we save all searches made by the user?<br>
   A: no, a user might search many time with slight diffrences due to his flexability, curiosity,or mistakes.
2. Q: should we let the user decide if to get a notification per search?<br>
   A: yes, we will have a checkbox for this perpes purpose.
3. Q: Can the user disable a spesific search notification?<br>
   A: Yes, we will display a button in the e-mail and notification that will do this.
4. Q: Can the user disable all existing notification at once?<br>
   A: Yes, we will display that options as well.
5. Q: When should we send the notification?<br>
   A: When an apartment is added, not once a day.
6. Q: Should a user be able to see all his latest saved searchs?<br>
   A: Yes, we will add this option. Through here the user will be able to delete searchs.
7. Q: Should we send notification if an apartments data changes?<br>
   A: No, we might send the same people many notifications about the same apartment.

## The Design, option 1:
### Back End:
1. new model of search:
        fields:<br>
        a. we need to save the searchs parameters: location, price range, number of rooms, basically all info used in searchs <br>
        b. searching user - who to send to.<br>
        c. search time - to know when it is out of date.<br>
 [model design in comments of issue #355](https://github.com/TechnionYearlyProject/Roommates/issues/335)
2. Add notification process to apartment adding route.

### Front End:
1. Add the checkbox to the search area.
2. Add search tab to user profile.
3. in sent mail add ability to turn of spesific search for notifiction as well as a link to the new apartment.

## The Design, option 2:
### Back End:
1. one entity to rull them all!:
have one variable that saves all users devided by searches, acoording to picture in the issue [#335](https://github.com/TechnionYearlyProject/Roommates/issues/335)<br>
2. once we finish adding the new apartment to the system we use its parametrs to find the people that made the closest search to this aprtment and notify them. we will start with the county, city and road of the apartment and continue the same way.<br>
3. when we look for the users we will check there time of search and delete all the old ones.<br>
4. every search we will save, will enter the user into the search entety into the appropriate route.<br>

### Front End:<br>
   stayes the same as in the first design.

## Designs Analysis:
### Save searches:
**Pros:**
1. Same flow as the rest of the project. one design flow helps better understand the project.
2. Easy to add new search parameters, we can change the model and after 2 days all the out of date search will get deleted. or we can temporeraly save new searches in a temporary collection and for 2 days check both collections and after that delete all old searches.
3. we can easily find a users searches.

**Cons:**
1. needs a lot of memory space. each search needs its own entity.
2. need to search through all the searches O(#users) time.

### Save searchers:
**Pros:**
1. easy to find searchers, just look in the right path and the rest to find a smaller number of users in O(1) time then find the right users.
2. tree design, very intuative. all of computer science stands on this. ;)

**Cons:**
1. Hard to add new search parameters. change the whole structure. move all users. might need a whole redesign.

## final decision:
first option!

