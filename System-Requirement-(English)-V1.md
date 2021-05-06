# System requirement

: **Location based review app for favorite restaurants**


## Contents
1. Login
2. Tutorial
3. Request permissions
4. Main screen


## Requirements
### 1. Login
- Before show login page, show animation screen.
- Make login feature (id, password)
- Make join feature
- Login and join feature should be connected with google account.
- If user complete to login, move to TUTORIAL screen.

### 2. Tutorial
- Make about 3~5 page for explaining app's features simply.
- Add skip button to move last screen for UX
- If tutorial screen is completed, move to REQUEST PERMISSION screen.

### 3. Request permission
- Pop up dialog to request location permission
- After finish, go to MAIN screen

### 4. Main screen
: There are 4 tabs. -> map, storage box, list of friends, My information

**4-1. Map feature based on current location**
- There is search restaurant feature on the top of map screen
- Show labeling of restaurant
- Add custom mark(=like star rating) above labeling if there is a review (or popup annotation)
- If tap friend's favorite restaurant, popup annotation(or custom mark) and show review on new page when tapped

**4-1-1. Review Page**
- User can see review and pictures
 : profile image, user's name, rating, enrolled time, review, good(heart) button, comment, saved feature, follow feature

**4-2. Storage box**
- There is a list of restaurant that user wants to go to.

**4-3. list of friends**
- If user tab the "friends", go to screen and then pop up dialog to request contacts permission
 -> The request of contacts permission is not required. (User can deny the permission.)
 -> If user approved the contacts permission, get the information from device's contacts.
- User can see list of friend
 -> If user click the friend, user can see the friend's favorite restaurant list. (This information is same with friend's storage list)
   
**4-4. My Information**
- User can see their profile. -> profile image, user's name
- log out feature

