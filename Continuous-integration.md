This page describes how to set up the project in [Travis-CI](https://travis-ci.org/)

A **.travis.yml** file has to be added to the project's root library, in witch the following items are specified:
* programming language
* java version
* os
* android components to be installed
* the sdk version used to compile the project
* a system image for an emulator to run the tests on

.travis.yml
`	language: android`
	`sudo: false`
	`android:`
	  `components:`
	    `- tools`
	    `- build-tools-25.0.2`
	    `- platform-tools`
	    `- extra-android-m2repository`
	    `- extra-google-android-support`
	    `# The SDK version used to compile your project`
	    `- android-25`
	    `# Specify at least one system image,`
	    `# if you need to run emulator(s) during your tests`
	    `- sys-img-armeabi-v7a-android-25`
	`jdk: oraclejdk8`
	`os:`
	  `- linux`
	`before_script:`
	  `- echo no | android create avd --force -n test -t android-21 --abi armeabi-v7a`
	  `- emulator -avd test -no-skin -no-audio -no-window &`
	  `- android-wait-for-emulator`
	  `- adb shell input keyevent 82 &`