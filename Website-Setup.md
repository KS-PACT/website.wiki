On this page, I will walk you through step-by-step how you are going to setup this website for a Windows machine. The instructions used to do the installation of this website for other operating systems might be very similar, but there will most likely be some small differences.

1. Download the source code from this GitHub repository onto your local computer.
2. Download NodeJS onto your local computer using the instructions found here: https://nodejs.org/en/download/
3. The last step will have created a NodeJS command prompt. Please open that command prompt and use that for the rest of the setup. I am going to refer to the NodeJS command prompt as "prompt" for the rest of the instructions, but please keep in mind that it is different from the standard command prompt that every Windows computer has.
4. In the prompt, find the directory where you saved the files from this GitHub repository.
5. Create a new directory within the initial website directory called "modules".
6. Navigate inside of the modules directory.
7. Install the express library by typing "npm install express --save".
7. a. This command is using the built in NodeJS package installer to install the package specified by the third word. The "--save" flag at the end of the command means that it is going to add that library to the list of dependencies for this software.
8. Install the EJS library by typing "npm install ejs --save".
9. Install the body-parser library by typing "npm install body-parser --save".
10. Install the express-session library by typing "npm install express-session --save".
11. Install the dateformat library by typing "npm install dateformat --save".
12. Install the pg-promise library by typing "npm install pg-promise --save".
13. To download PostGreSQL, go the to the following website: https://www.postgresql.org/download/windows/
14. Use the instructions on the above website to download and run the installer.
14. a. Use version 9.6 of PostGreSQL.
14. b. When you specify the password for the postgresql account when going through the wizard, be sure that you remember what that password is as you will need it later on.
15. Find the directory where you install PostGreSQL and open the directory.
16. Inside of that directory, locate the SQL Shell prompt and open it.
17. Log into the prompt using the defaults for the server, database, port, and username fields. Then use the password that you specified in the wizard when you were installing PostGreSQL.
18. Create a new user with the username "kspact" and the password "kspact" by typing "CREATE ROLE kspact PASSWORD 'kspact' SUPERUSER CREATEDB CREATEROLE INHERIT LOGIN;" into the SQL Shell prompt.
18. a. If you want to verify that you created the user correctly, type "SELECT * FROM pg_user;". If you see the "kspact" user in the list of usernames, then you correctly added the user.
19. Create a new database called "kspact" by typing "CREATE DATABASE kspact OWNER kspact;" into the SQL Shell prompt.
20. Close the SQL Shell prompt and reopen it.
21. When logging in, use the following information:
        Server: localhost (just press enter since this is the default)
        Database: kspact
        Port: 5432 (just press enter since this is the default)
        Username: kspact
        Password: kspact
22. 