Notes from SB3 setup on blizzard for Fall 2015

* Create directory ../SubmissionBox3 in web server area, copy in SB3 files
* Update apache to direct sb.teresco.org to the new directory
* chmod 700 scripts directory (it does not need to be served)
* Updated all web-facing files for new mysql user/pass combination, and DB name "SubmissionBox3"
* Create new database SubmissionBox3 in mysql

    mysql> create database SubmissionBox3;
