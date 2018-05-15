Hi everyone,


This week we had a special meeting of whole the group with David
Attendees:
David, Or, Idan, Chanan, Alon
please follow the bellow updates:

### Status Updates:
- Next week there is going to be another meeting of all the team with David at the same time as it was this week - Tuesday 10:30-11:30.
- The round-robin of team manager continues as usual - this week it is going to be myself (2nd week in a row), the substitute is Or.
- Every weak the manager and the team need to assign tasks for the week. previous tasks that are still in the TODO list are moved back to the backlog list. there should be no tasks in the in-progress list.
- large tasks need to be disassembled to smaller ones.
- tasks need to be focused and not too general.
- New tasks were assigned together with Or, Idan, Omri, please check out the backlog.
- @OrAbramovich presented the need to write tests so we won't fall on coverage, since we have already dropped from ~94-95% to ~91%.
- for the next 2 weeks, we should focus on preparations for the mid-semster-presentation. This requirement will be reflected in the tasks of the following weeks.
- Following David request to change methodology of working with git, we have decided to do it in the following way which will serve us best:
~ when working on a new feature, it shuold be implemented on a different branch.
~ when the feature is ready (implemented + tested) it can be pushed to master branch.
~ we are going to release a version on POC and on End of Semester.

this table sums it all:

| branch | compiles | tested |
|------|--------|-------|
|master|v|v|
|feature|||
|release|v||

Backlog:
![image](https://user-images.githubusercontent.com/16474068/40073817-9e2135c0-5880-11e8-98bd-b66d2a0ca607.png)

### Open issues and ARs for next week:
@Danielohayon
- User's Manual: How to publish new apartment #429 (part of #207)

@IdanYadgar
- Azure integration: Integrate with image storage #428

@chananbental
- Azure integration: Figure out if to use serverless or load blalancer #421

@omrihuller
- Create the POC presentation #425

@OrAbramovich :
- Back-end: Implement route delete '/users/conversation' #423
- Back-end: Support multiple ids on PATCH /users/notifications/:id #418
- Testing: Back-end: Create tests for route delete '/users/conversation' #424
- Create tests for PATCH /users/notifications/:id #426

@AlonTalmor
- upload to whatsapp the mail.json
- Back-end: Change GET /apartment to allow seding list of apartment ids (or string) #411
- Front-end: Fix the notifications after PATCH /user/notification route change #427
- Back-end: Fix bug found in POST reviews route #414

### General:
Please do your best. Good luck all !!!!! 🥇 

Alon.