# Design Choices
Following a MVC pattern on the back-end by Spring Boot, with the view exposed as a REST API for a proposed react native front-end. 

## Multiple Users
Initial design was configured for a single user logged into the system at a time. I considered switching to a thread-per-client model, but this would heavily limit interactions between threads (clients), and seems more like an anti-pattern. Instead, key user session data is stored in a central static collection. 

## Popups / Push Notifications
To push notifications/popups in app to a specific user, I'm approaching this by having async calls on the front-end to specific resource continuously. When the call returns a non-standard response, this is rendered in real-time. 

# Other Notes
	1. Constructing a user creates a user with an empty list of roles. Must add role after. 
	2. userRoles.getRoles() is unmodifiable. Use roles instead. 
	3. Walkers are created without Schedules. Have to set schedule manually.

 
