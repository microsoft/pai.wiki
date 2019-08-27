## 1.  Login using the default admin account
  * Use correct password => login successfully
  * User can logout
  * Use wrong password => login fails
  * Check admin user can list all users

## 2. Basic user management
* Use the admin account to create a new user
  * Login with correct password => login successfully
  * Check the user can change his own password
* Use the admin account to update the user's password
  * Check if the password is changed successfully 
* Use the admin account to delete the user's password
  * Check if the user is been deleted

## 3. VC access management
* Check admin user can submit job to any VC
* Use admin user to create a normal user, and grant some VCs
  * Check the user can access certain VCs
  * Check the user cannot access other VCs
* Use admin user to update a normal user's VC setting
  * Check the user can access certain VCs
  * Check the user cannot access other VCs
* Use admin user to update a normal user to a new admin user
  * Check the new admin user can access to any VC
