Build automatization files (gradle files) were available in the forked project;

however, every member of the team had to create a unique **local.properties** file (which was naturally included in the git ignore list), to be able to successfully run the program. This local.properties file is used to explicitly point to the location of the **Android sdk and ndk**.

eg. on a linux system:

`ndk.dir=/home/user/Android/Sdk/ndk-bundle`

`sdk.dir=/home/user/Android/Sdk`