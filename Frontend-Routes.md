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
  * page: Homepage
* path: `/signin`
  * component: Sign In        
* path: `/signup`
  * component: Sign Up

While Logged In As User:

* path: `/coffee-times`
  * component: meetingsIndex
* path: `/profile`
  * component: meetingsIndex (filter by: user_id/upcoming)
* path: `/profile/history`
  * component: meetingsIndex (filter by: user_id/history)
* path: `/users/edit`
  * component: UserProfile
* path: `/tea_times/meeting_id`
  * component: MeetingIndexItem

While Logged In as Host:

* path: `/profile`
  * component: meetingsIndex (filter by: user_id/upcoming)
  * toggle between meetings.host and meeting.attendee
* path: `/host/profile/history`
  * component: meetingsIndex (filter by: user_id/history)
  * toggle between meetings.host and meeting.attendee 
* path: `/host/users/edit`
  * component: HostProfile
* path: `/tea_times/new`
  * component: MeetingForm
* path: `/tea_times/meeting_id/edit`
  * component: MeetingForm