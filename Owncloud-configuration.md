So you have setup OwnCloud!

# Cannot find the Calendar or Contacts

No problem these are not automatically installed you simply need to do the following

* Finish the initial setup with a admin user/password
* Click on Apps and then the '+' button
* Click on the **recommended** link on the left (they don't appear in the regular lists of apps)
* Enable each app that you wish to have one at a time :+1:  


# Android Syncing : Contacts & Calendar
Now if you want a free open-source method to sync your ownCloud Contacts & Calendar with your Android, you can do the following:

### Setting up DAVdroid
You may use DAVdroid with a self-signed certificate. The certificate must be imported into the Android trust store, thus enabling access to your server for DAVdroid and other applications like the email app as well. Fortunately, the DAVdroid developer has some steps [here](https://davdroid.bitfire.at/configuration) to do that, which you have to do before adding your account to DAVdroid.

1. Download and install [DAddroid](https://f-droid.org/repository/browse/?fdid=at.bitfire.davdroid) via [F-Droid](https://f-droid.org/).
1. Go to Settings / Accounts.
1. Add a new DAVdroid account (Login with URL & user name).
1. Enter your server details (http://cloud.domain.tld/remote.php/caldav/) and click the "Next" action button.
1. Select the address book and calendar(s) you want to be synchronized and click the "Next" action button.
1. Enter the name for the account. It's recommended to use user@domain.tld as account name.
1. Click OK!

**Note**: If you add more calendars to ownCloud, you will have to setup DAVdroid again as it does not detect new calendars.

# Android Syncing: Files

Fortunately, ownCloud have their own Android app for accessing files. You can choose to pay for it on Google Play, or [download](https://f-droid.org/repository/browse/?fdid=com.owncloud.android) the free version from F-Droid. There is no difference in the app between the two repositories.