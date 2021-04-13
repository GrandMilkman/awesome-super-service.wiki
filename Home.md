Welcome to the awesome-super-service wiki!
# Awesome-Super-Service Project
this project allows users to exchange messages, store files
implemented security and segregation of roles based on groups
## Аrchitecture
* Users
* Messages
* Groups
* Content

***
1. Groups. Users are in groups; groups have a set of roles (for security). Thus, the binding of a user to roles occurs through groups;
2. Messages. Sending messages between users in different groups;
3. Files. Downloading and uploading files individually for each user;
4. Users. Administration of users within the application. Issuing various access rights to them.