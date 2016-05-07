Welcome to the TrainsInterface wiki!

List of things to implement:
* Send the user ID from the Webinterface  **carl Working on**
* Python HTN/demonstration implementation to replace heres-how using heres-how ROS API. Support saving and clean restart on queue active user change. **done**
* Logging implementation (list of actions executed, list of objects in each lunchbox at end, HTN output to file) **done**
* Undo on failed pickup/store attempt in tablebot_heres_how_action_executor **done**
* Error logging (record detected errors in pickup/store and use of undo) **done**
* Instructions/tutorial specifying target lunch type (main, fruit, snack, beverage)
* Script for object grasp benchmarking (try each grasp for each object a certain number of times and record success/failures).
* Substitution questions when applying learned task with missing objects. Log substitutions suggested and user's answers. **done**
* Schedule and description with appropriate links on homepage.
* Warning/extend time when actions are being executed but queue is expiring. **carl Working on**
* Notification via tab/title bar when you become the active user in the queue. **carl Working on**

Bugs:
* mjpegcanvas labels in wrong place on first call
* Nice error page when not logged in. **FIXED**
* Re-add success/attempts tracking to grasping pipeline and check grasp failure conditions for trying a given grasp. Currently, it might not allow using a grasp that has non-zero number of failures.
* Buy new soup/main item to replace soup and tuna salad.

