# Getting Started
To start running GymPals locally, here are the steps to follow. At the bottom, you will see the link to our deployed site. 

## Build and Development
To run GymPals locally, you will need to clone the [repository](https://github.com/isabellegoralsky/cs130-project) to your local machine. To do so, go to the directory you would like to place it in and run this command:

``` 
git clone https://github.com/isabellegoralsky/cs130-project.git
```

> Note: You must have npm installed to move on. 

Guide to the server directory and add a .env file. This file should look something like this: 
``` 
DBConnect = [MongoDB database]
TokenSecret = [Secret for token encryption and decryption]
``` 

You must install all the packages needed to run our app. First, guide to the client directory and install dependencies. You can do so by running these commands:

``` 
cd client
npm install
``` 

Then guide to the server directory and install dependencies. You can do so by running these commands: 

``` 
cd server
npm install
``` 

You must start the server in both of these directories by guiding to both server and client directories and running this command: 
``` 
npm start
``` 

After completing all these steps, you should be running locally. 
For the deployed website, please go here: [GymPals link](http://codede-appli-fvdybbpwqa6p-642374602.us-east-1.elb.amazonaws.com:8080/)