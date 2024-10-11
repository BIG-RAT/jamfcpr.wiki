![icon_128x128](https://github.com/BIG-RAT/jamfcpr/assets/22251543/bf3ef58a-801a-4c1a-aad2-59593ff6c8bc)

# Jamf CPR (Cloud Package Replicator) for JCDS2
* Update is not compatible with JCDS1.  
  
<img width="840" alt="282186321-8c13c817-2fcf-4cb0-b675-1e4c428dbbdb" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/810d158a-041d-4d61-9aec-bf7ae5af1b88">


* <img width="32" alt="Screenshot 2023-11-03 at 12 46 01 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/d46145d8-1172-44fa-a14c-6b7571bf3575"> - Add a server as a source or destination.<br>
* <img width="32" alt="Screenshot 2023-11-03 at 12 46 35 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/55870800-ae70-47dd-b8fc-de394208a8dd"> - Add a folder as a source or destination.  By mounting an on premise distribution point in the Finder you can replicate from Jamf Cloud.  Packages will download to ~/Downloads/jamfcpr if either 'Save' or 'Save Only' is selected for 'Options' and the destination is a Jamf Pro server.<br>
* <img width="32" alt="Screenshot 2023-11-03 at 12 46 52 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/06d8f88f-b3e7-45a9-8416-bd868893cdf8"> - Edit the display name or change username/password/API client/secret for the current source/destination.<br>
* <img width="32" alt="Screenshot 2023-11-03 at 12 47 07 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/1466f716-3c0d-4b00-8d1c-4dfef60e5d1c"> - Delete the currently selected source/destination.  Note, this will be deleted from both source/destination lists.<br><br>

* Support for using API Client:<br>
<img width="611" alt="Screenshot 2023-11-03 at 1 06 14 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/bab86f8d-e744-4807-b788-fa92b0fd5d11">

## Suggested permissions for the API client:
* > Create Categories
* > Read Categories
* > Create Packages
* > Read Packages
* > Update Packages
* > Delete Packages
* > Jamf Packages Action
* > Read Cloud Services Settings
* > Create Jamf Content Distribution Server Files
* > Read Jamf Content Distribution Server Files
* > Delete Jamf Content Distribution Server Files
* > Read Cloud Distribution Point
* > Update Cloud Distribution Point
* > Read Distribution Points

* <img width="32" alt="Screenshot 2023-11-03 at 1 10 48 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/abf9dd1b-47b0-40a6-81ce-b2a4ae052b5d"> - Access credentials stored for a particular server<br><br>

File share distribution points will be listed as available source/destination as \<sharepoint name> (\<Jamf Pro display name>). For example:<br>
<img width="330" alt="Screenshot 2024-02-07 at 8 08 08 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/4592d1e0-5df3-4522-8792-7409a13def39">


If the file share distribution points aren't showing up or the list needs updating click the edit button, <img width="32" alt="Screenshot 2023-11-03 at 12 46 52 AM" src="https://github.com/BIG-RAT/jamfcpr/assets/22251543/06d8f88f-b3e7-45a9-8416-bd868893cdf8">, and re-authenticate to the Jamf Pro server.<br>
***


Replication from the command line is available with the following switches:
* -source: Switch is required.  URL of the source.  URL can be either a Jamf Pro server (https://your.jamfcloud.server) or a directory path.
* -sourceUser: Only required if there are multiple credentials (usernames) stored for the source.
* -destination: Switch is required.  URL of the destination.  URL can be either a Jamf Pro server (https://your.jamfcloud.server) or a directory path.
* -destinationUser: Only required if there are multiple credentials (usernames) stored for the destination.
* -syncOption: Available options are "Force Sync", "Save", and "Save Only"

Credentials must be saved in the keychain (using the app) and at least one file must be replicated to/from a directory before command line replication will work.  By default only packages that need to be updated will replicate.

Example (that forces all packages to replicate):<br>
```/Applications/jamfcpr.app/Contents/MacOS/jamfcpr -source https://<dev>.jamfcloud.com -sourceUser jpdevadmin -destination https://<prod>.jamfcloud.com -destinationUser jpprodadmin -syncOption "Force Sync"```

