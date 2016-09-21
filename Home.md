# How to use
### Set up Go
[https://golang.org/doc/install](https://golang.org/doc/install)
### Set up Streamplayer
Download the latest version of Streamplayer

Unzip to wherever

Navigate to the folder where you just unzipped Streamplayer using your terminal/cmd of choice

Go to "main" folder

Execute "go build streamplayer.go"

This will create an executable. Now create an environment variable called "STREAMPLAYER" and add it to your path. It should point to the folder in which you have your executable.

Now you can run Streamplayer from your terminal/cmd from anywhere by executing "streamplayer <channel> <quality>".

First run will create conf.json configuration file (if it doesn't exist) from which the path to your player is taken, so you can only change it after that.