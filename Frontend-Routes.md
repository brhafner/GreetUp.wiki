The components are organized as follows:
* Root
    * App
       * NavBar
       * (main component goes here)
       * Footer

***

The following routes, defined in App, will render components between NavBar and Footer.

While Logged Out:

* path: `/`
  * page: splash
* path: `/login`
  * component: Sign In        
* path: `/signup`
  * component: Sign Up
***
While Logged In As User:

* path: `/groups`
  * component: groupsIndex
* path: `/groups/new`
  * component: groupsForm
* path: `/groups/groupId`
  * component: groupShow
***
* path: `/groups`
  * component: groupsIndex
* path: `/groups/new`
  * component: groupsForm
* path: `/groups/groupId`
  * component: groupShow
***
* path: `/groups/groupId/events`
  * component: EventIndex
* path: `groups/groupId/events/new`
  * component: eventForm
* path: `groups/groupId/eventId`
  * component: eventShow
***
* path: `/profile/myGroups`
  * component: groupIndex (filter by: groupees)
* path: `/profile/myEvents`
  * component: EventIndex (filter by: attendances)
* path: `/users/edit`
  * component: UserProfile

***
Bonus While Logged In as Organizer:

* path: `/profile`
  * component: organizerProfile

* path: `/host/profile/myGroups`
  * component: groupsIndex

