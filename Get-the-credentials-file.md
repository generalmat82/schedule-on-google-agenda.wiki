# To get the credential file

***

## Create OAuth consent screen

1. from the dashboard go in the navigation menu
2. in `APIs & Services` select `OAuth consent screen`
3. select the external option
4. press `create`
5. put an app name
6. add a support email(the one you are using to make the cloud)
7. at the bottom of the form in "Developer contact information" add your email address
8. press `save and continue`
9. press `Add or remove scope`
10. search for the scope "/auth/calendar"
11. select the scope "/auth/calendar" from the api "Google Calendar API" with the description "See, edit, share, and permanently delete all the calendars you can access using Google Calendar" and press `update`
12. press `save and continue` two times.

***

## make a new credential and download it
1. in `APIs & Services` select `Credentials`
2. press `create credentials`
3. press `OAuth client ID`
4. select the `desktop app` for the "Application app" and give it a name
5. press `create`
6. press `download json`