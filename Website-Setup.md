This page is a step-by-step instruction manual on how to setup this website for a Windows machine. The instructions are written for a Windows operating system, but will most likely apply for the most part to other operating systems.

1. Download the source code from this GitHub repository onto your local computer.
2. Download NodeJS onto your local computer using the instructions found here: https://nodejs.org/en/download/
3. The last step will have created a NodeJS command prompt. Please open that command prompt and use that for the rest of the setup. I am going to refer to the NodeJS command prompt as "prompt" for the rest of the instructions, but please keep in mind that it is different from the standard command prompt that every Windows computer has.
4. In the prompt, navigate into the directory where you saved the files from this GitHub repository.
5. Install the express library by typing "npm install express --save".
  * This command is using the built in NodeJS package installer to install the package specified by the third word.
  * The "--save" flag at the end of the command means that it is going to add that library to the list of dependencies for this software.
6. Install the EJS library by typing "npm install ejs --save".
7. Install the body-parser library by typing "npm install body-parser --save".
8. Install the express-session library by typing "npm install express-session --save".
9. Install the dateformat library by typing "npm install dateformat --save".
10. Install the pg-promise library by typing "npm install pg-promise --save".
11. To download PostGreSQL, go the to the following website: https://www.postgresql.org/download/windows/
12. Use the instructions on the above website to download and run the installer.
  * Use version 9.6 of PostGreSQL.
  * When you specify the password for the postgresql account when going through the wizard, be sure that you remember what that password is as you will need it later on.
13. Find the directory where you install PostGreSQL and open the directory.
14. Inside of that directory, locate the SQL Shell prompt and open it.
15. Log into the prompt using the defaults for the server, database, port, and username fields. Then use the password that you specified in the wizard when you were installing PostGreSQL.
16. Create a new user with the username "kspact" and the password "kspact" by typing "CREATE ROLE kspact PASSWORD 'kspact' SUPERUSER CREATEDB CREATEROLE INHERIT LOGIN;" into the SQL Shell prompt.
17. a. If you want to verify that you created the user correctly, type "SELECT * FROM pg_user;". If you see the "kspact" user in the list of usernames, then you correctly added the user.
18. Create a new database called "kspact" by typing "CREATE DATABASE kspact OWNER kspact;" into the SQL Shell prompt.
19. Close the SQL Shell prompt and reopen it.
20. When logging in, use the following information:
        Server: localhost (just press enter since this is the default)
        Database: kspact
        Port: 5432 (just press enter since this is the default)
        Username: kspact
        Password: kspact
21. Open the directory of files that you got from this GitHub repository.
22. Within the website directory, there is a directory called "db" that contains all the scripts to setup the database.
23. Determine the location of the "db" directory from the drive (ex: C or D drive) level.
24. Back in the SQL Shell prompt, type "\i '<path-to-db-directory>/CreateTables.sql';" to create the required tables.
  * Keep in mind that the slashes in the path to the file to import need to be forward slashes.
  * Make sure that you are using single quotes around the file path, not double quotes.
25. Back in the SQL Shell prompt, type "\i '<path-to-db-directory>/CreateViews.sql';" to create the required views.
26. Back in the SQL Shell prompt, type "\i '<path-to-db-directory>/AddTestData.sql';" to add test data.
27. Close the SQL Shell prompt.
28. Go to the NodeJS prompt and navigate to the "website" directory which is the root of the files from this GitHub repository.
29. To start the website locally, type the command "node server.js".
  * Keep in mind that this starts the server. When this prompt is closed or interrupted, the server will crash and will no longer server the website.
30. Open a web browser and go to "localhost:8080".