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

## The Desgin:
### Back End:
    1. new model of search:
        fields:
        * we need to save the searchs parameters: location, price range, number of rooms, basically all info used in searchs
        * searching user - who to send to.
        * search time - to know when it is out of date.
    2. Add notification process to apartment adding route.

### Front End:
    1. Add the checkbox to the search area.
    2. Add search tab to user profile.
    3. in sent mail add ability to turn of spesific search for notifiction as well as a link to the new apartment.