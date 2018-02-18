# 1. User Requirements

## 1.1 Registration
  * 1.1.1 Users shall be able to sign up by providing necessary personal information.
  * 1.1.2 Users shall be able to sign up by linking their Facebook account.

## 1.2 Registered Users

### 1.2.1 Profiles 
* 1.2.1.1 Users shall be able to customize their profiles by changing/adding profile photos, and including a short bio and/or personal details.
* 1.2.1.2 Users shall be able to see the profile pages of other users.
* 1.2.1.3 Users should be able to decide on who can see their profiles and who cannot.
* 1.2.1.4 Users shall be able to **follow** other users.
* 1.2.1.5 Users shall be able to rate and/or comment on other users.
* 1.2.1.6 User profiles should contain a short list of events which the user has attended.

### 1.2.2 Messaging
* 1.2.2.1 Users shall be able to message other users.
* 1.2.2.2 Users shall be able to decide if they want to receive messages from **strangers**.

### 1.2.3 Recommendations
* 1.2.3.1 Users shall be able to **watch** certain event types to get notifications.
* 1.2.3.2 Users shall be able to **block** certain the event types to avoid spamming.
* 1.2.3.3 Users should be able to get notifications about events that the users they **follow** will attend.

### 1.2.4 Tags 
* 1.2.4.1 Users shall be able to classify events using tags.
* 1.2.4.2 Profiles should include tags that the user is interested in.
* 1.2.4.3 Users shall be able to classify events by their locations.

### 1.2.5 Searching
* 1.2.5.1 Users shall be able to search events by name.
* 1.2.5.2 Users shall be able to search events by tags.
* 1.2.5.3 Users shall be able to search for other users.
* 1.2.5.4 Users shall be able to search and filter events by location.
* 1.2.5.5 Users shall be able to filter their search by ratings.
* 1.2.5.6 Users shall be able to search for events by applying date restrictions.

### 1.2.6 Events
* 1.2.6.1 Users shall be able to create pages for both upcoming and past events.
* 1.2.6.2 Users shall be able to mark upcoming events as going and past events as attended.
* 1.2.6.3 Users shall be able to annotate event information and multimedia added to an event page with explanations, questions, answers, location  and links.
* 1.2.6.4 Users shall be able to see highly voted, nearby upcoming events in their homepage labeled with the tags they are watching.
* 1.2.6.5 Users shall be able to rate or put comments reflecting their experience on cultural event pages.
* 1.2.6.6 Users shall be able to share cultural events.
* 1.2.6.7 Users shall be able to **follow** cultural events.

### 1.2.7 User Interface
* 1.2.7.1 Users should be able to change the website’s color scheme.
* 1.2.7.2 Users should be able to change to night mode.
* 1.2.7.3 At least one of the color schemes should be suitable for colorblind people.

## 1.3 Guest Users

* 1.3.1 Guests shall be able to see event pages created by users.
* 1.3.2 Guests shall be able to see comments and ratings of users.
* 1.3.3 Guests shall see a search bar in the homepage.

--------------
# 2. Non-functional Requirements

### 2.1 Availability and Accessibility
  * 2.1.1 The system should work on any web browsers.
  * 2.1.2 The system should be available %99 of the time.
  * 2.1.3 If a failure happens, system should be back up within 1 hour.
  * 2.1.4 The application shall be provided for both web and mobile platforms.

### 2.2 Performance and Response time
  * 2.3.1 The system shall work with up to a thousand users without crashing.
  * 2.3.2 The system shall respond to all search requests in 1 seconds.

### 2.3 Reliability
  * 2.3.1 The system shall back up its database every 1st and 15th day of the month to prevent user related data loss.
  * 2.3.2 The system shall encrypt all user passwords before storing them in the database.

### 2.4 Security
  * 2.4.1 The system should use HTTPS, so that the traffic between browser (or app) and the web server is encrypted.
  * 2.4.2 System should deny requests if excessive amount of requests has been made.
* ##### 2.4.3  System should be secure against: 
    * 2.4.3.1 SQL injections.
    * 2.4.3.2 Cross site scripting.
    * 2.4.3.3 File upload vulnerabilities.

* 2.4.3 System should not create weak session IDs so that session hijacking is impossible.  

### 2.5 Portability
  * 2.5.1 The application shall be compatible with various Android devices and web browsers.

### 2.6 Annotations
  * 2.6.1 Web Annotation Protocol shall be used to store annotations.
  * 2.6.2 The annotations shall be tested to assure validity. 
  * 2.6.3 JSON-LD shall be used for annotation representation according to W3C documentation.

### 2.7 Documentation / Coding Style
  * 2.7.1 Documentation and coding style should be consistent with the standard of the language used. For example, if Python will be used for back-end, PEP-8 style guide should be followed.



## Glossary

* Strangers: Users which a user doesn't follow.

* Watching: If certain users are watching an activity type (i.e. musicals), they will be alerted when that type of activity is coming up.

* Encryption : The process of encoding a message or information in such a way that only authorized parties can access it 

* HTTPS : HTTPS (HTTP Secure) is an adaptation of the Hypertext Transfer Protocol (HTTP) for secure communication over a computer network, and is widely used on the Internet. In HTTPS, the communication protocol is encrypted by Transport Layer Security (TLS), or formerly, its predecessor, Secure Sockets Layer (SSL).

* Cross site scripting : Injecting malicious Javascript code.

* Hijacking : Stealing someone's session ID and pretending as the victim. Guessable session ID's can lead to session hijacking.
