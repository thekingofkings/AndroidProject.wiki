# Where to add the user generated data into local database


## The Local DB tables

There are **8** tables in total in the client-side local DB. When the Internet connection to server is not available, user generated data is stored in the local DB first. At a later time, when the Internet connection is restored, we synchronize the local DB with server.

The **8** tables are 
- Users
- activities
- activity_tracks
- sleep_tracks
- sleep_disturbances
- sleep_rituals
- sleep_track_rituals
- sleep_track_disturbances



## Table *Users*

Tract the registered user of the current cellphone.

**User registration**: 
The `StartActivity` class has a `goUserInfoRegister` function, which opens the `UserInfoRegister` activity. This class will receive register input from user and create a new user in remote server. We add `dbHelper_local.insertUser` in the end of `onSaveClickListener` to save the user into local DB as well.


**Offline mode**: Each time the *sleep tight* program resumes, it will check the validity of current user. To do so, it first check the remote server. When the remote server failed, it check the local DB. In `StartActivity` there is a `userInLocalDB()` function, which judges whether the user is in the local DB. Essentially, it reads the local database and finds the current user ID with `dbHelper_local.curUserID()`.

**Add user to local DB if missing**:
Every time the `StartActivity` runs, its `onRequestEndListener` will check the validity of current user with remote server. In the listener, we insert the new user if it is missing from local DB, by calling `dbHelper_local.insertUser()`.


## Table *activities*

**activities** table tracks before-bed activity categories.

**Insert activities**: There are two functions `insertActivities()` and `insertInto_ActivityDB()` in the `dbHelper_local` class. We add newly created activity category into local DB in the `actionItemClickListener` of class `AddActivityView`.


**Find activities**: The `dbHelper_local` class also has a helper function `findActivities()` which check whether the given *activity category* is already inserted into database.


**Insert Activities without redundancy**: The `insertInto_ActivityDB()` function from `dbHelper_local` will first check the existence of given activity category with `dbHelper_local::findActivities()`.


## Table *activity_tracks*

Table *activity_tracks* contains all activities falling in various categories.

**Insert activity_tracks**: There are two functions `insertActivityTracks()` and `insertInto_ActivityTrackDB()` in the `dbHelper_local` class. We add newly created activity into local DB in the `actionItemClickListener` of class `AddActivityView`.



## Table *sleep_tracks*

Table *sleep_tracks* contains all sleep tracks.

**Insert sleep tracks**: In the `AddSleepDiaryActivity` class, there is an `updateDate()` function, which puts the sleep tract data into both remote server and local database. The inserting to local DB is implemented by `dbHelper_local.insertSleep_tracks`.



## Table *sleep_disturbances*

Table *sleep_disturbances* tracks all disturbance category.

**Add sleep_disturbances**: In the setting menu, we can edit *sleep disturbances*. I call the `dbHelper_local::insertSleepDisturbances()` in the `addActivityBtnClickListener` of `AddSleepDisturbActivity` class.



## Table *sleep_rituals*

Table *sleep_rituals* tracks all ritual category.

**Add sleep_rituals in Settings**: In the setting menu, we can edit *sleep rituals*. I call the `dbHelper_local::insertSleepRituals()` in the `addActivityBtnClickListener` of `AddBeforeBedActActivity` class. When we add new **sleep rituals** in the **Settings** menu, this is the place that also puts the new ritual into local DB.


**Add sleep_rituals when adding sleep tracks**: when adding a new **sleep tracks**, the users are required to select a list of **sleep_rituals** to add as well. In the function `updateData()` of `AddSleepDiaryActivity` class, the selected rituals in variable `Pie.getInst().beforeBedActArr` are sent to server and saved to local DB.  

- The `dbHelper_local::findSleepRituals()` is called on each ritual. If the ritual does not exist, `-1` is returned. Otherwise, the corresponding `sleep_ritual_id` is returned.
- If the ritual does not exist, use `dbHelper_local::insertSleepRituals()` to insert the new ritual. This function returns the `sleep_ritual_id` of newly added ritual.


## Table *sleep_track_rituals*

Table *sleep_track_rituals* is a cross-reference table tracks the many-to-many relations between *sleep_tracks* and *sleep_rituals*. In the function `updateData()` of `AddSleepDiaryActivity` class, the selected rituals are stored in variable `Pie.getInst().beforeBedActArr`, which is an `ArrayList<String>`. We iterate through the list and add each `sleep_track_ritual` into local DB.

**Add sleep_track_rituals**: call `dbHelper_local::insertSleepTrackRituals()` inside the function `updateData()` of class `AddSleepDiaryActivity`.

- insert `sleep_tracks` first and get its id `sleep_track_id`
- The `dbHelper_local::findSleepRituals()` is called on each ritual. If the ritual does not exist, `-1` is returned. Otherwise, the corresponding `sleep_ritual_id` is returned.
- If the ritual does not exist, use `dbHelper_local::insertSleepRituals()` to insert the new ritual. This function returns the `sleep_ritual_id` of newly added ritual.
- The `dbHelper_local::insertSleepTrackRituals()` is called to insert an `sleep_tract_rituals` object into local DB.



## Table *sleep_track_disturbances*

Table *sleep_track_disturbances* is a cross-reference table tracks the many-to-many relations between *sleep_tracks* and *sleep_disturbances*. 

*This table is almost the same with `sleep_track_rituals` table.* In the function `updateData()` of `AddSleepDiaryActivity` class, the selected rituals are stored in variable `Pie.getInst().sleepDisturbArr`, which is an `ArrayList<String>`. We iterate through the list and add each `sleep_track_disturbances` into local DB.