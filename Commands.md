# Commands
All commands for Reginald require the prefix $ to be recognized. Reginald does not activate based off of a keyword in the message.
_italicized commands_ require arguments to be fulfilled by Reginald. These commands will list their accepted arguments. There are future plans to update Reginald to accept no arguments for these commands and list the recognized arguments when no argument is given. 
All commands are caps sensitive as well, so be sure to input the command exactly as noted on this page. 
***

## General Commands
These commands are meant for anyone in the discord regardless of roles to use. 
* **commands**

A link to this page will be given to the user for them to reference. 

* **hello**

Reginald will respond hello to the user

* **_locations_**

Depending on the argument provided, Reginald will provide the user a list of the locations or assign the corresponding location to the user.
>   * 1: assigns the Kinloch Park location
>   * 2: assigns the Nautilus location
>   * 3: assigns the North Miami Beach location
>   * info: lists the locations available for assignment
>   * purge: clears the user of all location tags. 

* **_password_**

Reginald will alert TAs that the user needs assistance with whatever is provided for the argument of the command. This does not work as a password reset for whatever service or platform you require assistance for. To request a password reset, please seek the password reset form of the respective platform or service. 
>   * The argument for $password are user defined. The argument will not change the response given, only clarifies what the user needs help with to the TA. 

* **roles**

Reginald will list all the roles in the discord. 

* **staff**

This will cause Reginald to alert the TAs online that the user is requesting to be marked as staff for one of the various locations. Reginald **will not** assign the role due to a lack of a method for Reginald to verify the user as a staff member. 

* **student**

Reginald will assign the user the student role so they can access certain text channels in the discord. This will not open location channels to the user. The user will need to use the $locations command in order to access location specific channels. 

* **students**

Reginald will tell the user the number of users in the discord with the student tag at the time of the message. 

* **TAs**

A list of the TAs current marked as online will be given to the user. 

## Administrator commands
These commands cannot be used by most users in the server and will require either the teacher assistant tag or administrator tag. 

* **_purge_**

Reginald will check to see if the user is an administrator to the server. If the user passes the check, Reginald will purge the server of all users with the student or any of the location tags (starting with student, then working its way through the locations to purge any users who did not self identify as a student). Currently, users marked with the staff tag are exempt from the purge but that may be subject to change in future updates. **Note:** it is also possible that $purge will be modified to be a command that does not require any argument in a future update, the wiki will reflect the change should it go live. 
>    * server: performs the intended function described above



