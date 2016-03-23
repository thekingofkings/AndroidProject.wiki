# How to check the availability of Internet?


## Utility function

There is a utility function `SystemUtil.isConnectNetwork()` that tests the availability of Internet. 



## User registration check

The `SystemUtil.isConnectNetwork` is first called in the `StartActivity::onResume()`. Here, it tests the Internet connection to decide whether the user is registered or not.

**Change made**: if the Internet is not available, I'll check local DB to find current user. If the user exists in the local DB, end all Internet request and moves on with offline mode.


## Activity Track Internet check

In the `actionItemClickListener` of class `AddActivityView`, there is one line which inserts data to remote server. 

     _controller.reqeustAddActivityTrack((int) $actionId, strHandleTime, null);

We add the `SystemUtil.isConnectNetwork()` check before it.


## Add sleep diary Internet check

In the `AddSleepDiaryActivity::updateData()`, the following line add `sleep_tracks`, `sleep_track_rituals`, and `sleep_track_disturbance` into remote server.

     _sleepCtrl.requestAddSleepInfo(strToBedTime, _sleepLetency, strWakeUpTime, 
          strOutBedTime, strDiaryDate, sleepQuality, kAwakeCount, awakeDuration,
          Pie.getInst().beforeBedActIdArr, Pie.getInst().sleepDisturbIdArr);

Now we add the Internet check widget before it.


## Settings - add *sleep_rituals* or *sleep_disturbances*

In the `AddBeforeBedActActivity::addActivityBtnClickListener()`. 
     
     _controller.requestAddBeforeBedAct(ritualName);

adds new ritual to remote server.


In the `AddSleepDisturbActivity::addActivityBtnClickListener()`. 
     
     _controller.requestAddSleepDisturb(disturbName);

adds new disturbance to remote server.

Before both communication with remote server, we check the Internet availability.