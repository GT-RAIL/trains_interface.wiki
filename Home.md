Welcome to the TrainsInterface wiki!

List of things to implement:
* Send the user ID from the Webinterface  **carl Working on**
* Python HTN/demonstration implementation to replace heres-how using heres-how ROS API. Support saving and clean restart on queue active user change. **done**
* Logging implementation (list of actions executed, list of objects in each lunchbox at end, HTN output to file) **done**
* Undo on failed pickup/store attempt in tablebot_heres_how_action_executor **done**
* Error logging (record detected errors in pickup/store and use of undo) **done**
* Instructions/tutorial specifying target lunch type (main, fruit, snack, beverage) **done**
* Script for object grasp benchmarking (try each grasp for each object a certain number of times and record success/failures).
* Substitution questions when applying learned task with missing objects. Log substitutions suggested and user's answers. **done**
* Schedule and description with appropriate links on homepage.
* Warning/extend time when actions are being executed but queue is expiring. **carl Working on**
* Notification via tab/title bar when you become the active user in the queue. **done**
* ROS param for turning off suggestions. Instead provide message saying something like, "This action cannot be executed since not all input items are available" and then fail, requiring them to fall back to executing multiple pickup & store actions. **done**

Bugs:
* Item removed from options even if multiple options are available e.g., storing Milk1 appears to remove Milk from the dropdown even if Milk2 is available. Would like to have all items detected at initialization listed in the dropdown and then use substitutions to resolve errors. **Done not tested**
* Subtasks not shown for learned tasks. Need method to recover from a partially-executed grouped task.
* Somehow got into state with blank input on a PackLunch action (no items listed in dropdown). Maybe replicate by: pickup, store, group, pickup & store where failure occurs, recover by executing mandatory store action, save task and execute PackLunch. Aaron, will try to discover exact steps to reproduce.  
* UI not disabled after subsitution question answered. **Done**
* mjpegcanvas labels in wrong place on first call
* Nice error page when not logged in. **FIXED**
* Re-add success/attempts tracking to grasping pipeline and check grasp failure conditions for trying a given grasp. Currently, it might not allow using a grasp that has non-zero number of failures.
* Buy new soup/main item to replace soup and tuna salad.

