# How to check the availability of Internet?


## Utility function

There is a utility function `SystemUtil.isConnectNetwork()` that tests the availability of Internet. 



## User registration check

The `SystemUtil.isConnectNetwork` is first called in the `StartActivity::onResume()`. Here, it tests the Internet connection to decide whether the user is registered or not.

**Change made**: if the Internet is not available, I'll check local DB to find current user. If the user exists in the local DB, end all Internet request and moves on with offline mode.


## Activity Track Pushing check

In the `actionItemClickListener` of class `AddActivityView`, there is one line which inserts data to remote server. 

     _controller.reqeustAddActivityTrack((int) $actionId, strHandleTime, null);

We add the `SystemUtil.isConnectNetwork()` check before it.
