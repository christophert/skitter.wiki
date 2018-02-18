# Skitter
Skitter is a twitter-esque clone that was developed for CSEC380, a project designed by Chaim Sanders. The intention is to create a secure, twitter-like clone that seeks to replicate a subset of twitter's features. 

## Documentation Procedure
**As a developer I would like to have documentation about how to implement the application**

The primary means for editing this documentation is through google drive, a shared document editing platform. The viewable link will be located here. If you wish to edit the documentation then you will have to contact one of the people on the development team, located on the title page of this document.

In addition, all important documentation will be located on the github repository.

**As a developer I would like to use test-driven development in order to write my code, as a result test cases need to be generated.**

Test driven development is the concept of developing the code around tests that are written prior to the main development of the code. The intended test frameworks that will be used are:

| Test Framework| Purpose       |
| ------------- |:-------------:|
| Selenium      | User interface testing|
| JMeter | Load balance testing and stress testing     |
| JUnit | Backend testing (both database testing and server-side tests)    |
| Mocha | Presentation layer testing (NodeJS)   |


The tests themselves will be behavioral driven and will require confirmation from all developers working on the project to guarantee that the test tests the intended feature component.


As we follow the microservices architecture (described in the above topology) we are segregating servers as much as we possibly can to avoid a single point of failure. Ideally we would have a vpn separating the entire server architecture from the public internet (spare the load balancer). This topology will provide a clean and elegant solution to the development of our Skitter Application.


As a developer I would like all of the various infrastructures to be in a state where they are ready to host web applications.

Our infrastructure can be deployed easily through the use of docker. There are a collection of docker containers that are all tied together through a docker-compose file that can be easily launched through a docker commandline. 

### Notes on UML:

UML (Unified Modeling Language) diagrams will be broken out into multiple parts throughout this document. Any applicable UML for the current topic will be included below the topic description to assist with development. At the very end of this document there will be a set of fully completed UML Diagrams that detail the end to end system. The intention is to help developers and readers understand how this system is composed. 


## Feature List
### Server Structure

As a developer I would like to have a resilient front end to balance the load for my various servers

As a developer I would like to be able to test the load my servers can handle in a reproducible way.

As a developer I would like to use test-driven development in order to write my code, as a result test cases need to be generated.

### Authentication

As a user I’d like to be able to login and be presented with a website that presents all the features (non-functional yet) and information (placeholders) needed so that I can use Skitter on all popular browsers.

### Tutorial and Profiling

As a user I’d like the experience to be as seamless as possible so that I can easily understand and leverage the features of the platform.

A user wants to be able to change their display name, email, and profile image.

### Posting/Viewing Skits

As a user I would like to be able to add Skits (tweets) so that people can see what I am up to

### Advanced Skits Features


As a user I would like to be able to remove Skits in case I make a mistake while posting

As a user I would like a centralist of all my Skits so I can see what I’ve said in the past.

Users would like to be able to search for other users so they can read their Skits

### Following Users

As a user I would like to be able to follow other users, adding the followed user’s Skits to my central list.

### Replying to other User’s Skits

Users would like to be able to reply to other user’s skits and have the replies show up on their central list.

