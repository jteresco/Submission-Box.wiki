Notes from SB3 setup on blizzard for Fall 2015

* Create directory `.../SubmissionBox3` in web server area, copy in SB3 files
* Update apache to direct sb.teresco.org to the new directory
* `chmod 700 scripts` directory (it does not need to be served)
* In `scripts`, `editEntry`, `newEntry`, and `removeEntry` should be symbolic links to `edit_database`, not actual copies of the file (should be this way in GitHub now)
* Updated all web-facing files and scripts for new mysql user/pass combinations, and DB name "SubmissionBox3"
* Create new database SubmissionBox3 in mysql

`mysql> create database SubmissionBox3;`

* Create users to access this new DB.


     create user 'sb3webuser'@'localhost' identified by 'USERPASSWORD';
     create user 'sb3adminuser'@'localhost' identified by 'ADMINPASSWORD';
     grant all privileges on SubmissionBox3.* to 'sb3adminuser'@'localhost';
     grant select on SubmissionBox3.* to 'sb3webuser'@'localhost';
     grant insert on SubmissionBox3.* to 'sb3webuser'@'localhost';
     grant update on SubmissionBox3.* to 'sb3webuser'@'localhost';

Then run commands in `scripts/CreateDatabase.sql`

`mysql -u sb3adminuser -p SubmissionBox3 < CreateDatabase.sql`

(Note that the original had an incorrect type for StudentID in the Submission table).

* Added my courses and a test student with enrollment in those courses

* Verify/fix permissions and ownership to 770 for courses directory all directories course directories within, owned by terescoj:sbwrite

