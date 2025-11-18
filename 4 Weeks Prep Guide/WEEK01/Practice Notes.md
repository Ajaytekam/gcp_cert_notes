
* Groups and Users Creation 
	 * When you create user in the Admin console, it won't reflect in the GCP console, you have to first assign user into a group, then it will be visible. 
	 * Same with the group, first create the group in admin console and then add the group principle in GCP console at Org/Folder/Project level. Also remember the groups are visible at the level where you have added it or below level. 
* Service Accounts: 
	* Create Service accounts in a project and then you can grant them permission to project or org level. 
	* Also to generate the `iam.managed.disableServiceAccountKeyCreation` org policy to allow the service account key creation.   