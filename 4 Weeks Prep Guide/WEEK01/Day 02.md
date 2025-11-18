```toc
```

## Custom Roles

* Custom roles are user defined roles with a specific set of permissions tailored to the specific needs/use-cases. This gives **least privilege** access instead of granting broad roles.
* Custom roles must include only valid permissions supported by services. The supported permissions list can be found [here](https://cloud.google.com/iam/docs/custom-roles-permissions-support).
* Lifecycle Stages of Custom Roles: Helps with governance of custom roles, teams will know which roles are experimental vs production. You can move roles forward or backward between stages (ALPHA → BETA → GA or GA → DEPRECATED). Default lifecycle will be set to alpha while creating the roles, unless you specify. 
	* ALPHA:
		* Initial creation stage.
		* The role is not ready for production.
		* Only IAM admins who created it should test it.
		* Useful when you’re experimenting with permissions.
	 * BETA:
		 * More stable than ALPHA, but **still experimental**.
		 * May be used in limited environments like **pre-prod** or **staging**.
		 * Signals that the role is **still being tested** before rollout.
	* GA (Generally Available):
		 * Production-ready.
		 * Fully supported and available for assignment across users, groups, and service accounts.
		 * This is the stage you set once you’re confident the role is correct and stable.
	* DEPRECATED :
		- Role is **phased out**.
		- Can no longer be assigned to new members.
		- Existing assignments still work, but you should migrate users to a different role.
		- Useful when permissions in the role are no longer relevant (e.g., service API retired).

Billing Notes: https://tutorialsdojo.com/google-cloud-billing/