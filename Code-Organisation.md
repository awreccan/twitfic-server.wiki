These are some opinions on how to organise into repo(s) a project with a Java backend built with Maven, and an Angular frontend talking to its REST API. My preliminary considerations include:
* deployment: 1 or 2 repos based on whether I want to deploy to the same or separate servers
* integration tests: they require 1 repo with an (ideally) unified/one-command build process
* version control:
 * 1 repo: + same-commit changes to both front- and backend code due to a REST API change; - messy git logs containing both frontend and backend changes
 * 2 repos: + frontend and backend changes are recorded in separate, clean git logs; - REST API changes need some sort of manual versioning (like [Swagger](http://swagger.io)) or corresponding commits need to be marked with the same tag

(It occurs to me that my preference for a common project that's generally contrary to the opinions listed below is probably because of Conway's law, as I'm a one-man developer team right now.)

One repo:
* [How to test Server-Client (Java/Maven) (stackoverflow)](http://stackoverflow.com/questions/16565407/how-to-test-server-client-java-maven): One maven project with subprojects for client, server, and int-tests

  1 or 2 deployments, int-tests solved, vc solved but messy git logs

  needs js build tools (but that can be overcome by making the client subproject a frontend-maven project)
* [Frontend Maven Plugin (github)](https://github.com/eirslett/frontend-maven-plugin): unified build

  1 deployment, int-tests solved, vc solved but messy git logs
* [Java Maven AngularJS Seed Project (dzone)](https://dzone.com/articles/java-maven-angularjs-seed): unified build with bower pre-installed -> might as well go with frontend-maven-plugin as it installs bower/npm/node/grunt/gulp etc during the build
* [Spring MVC | AngularJs Sample App (github)](https://github.com/jhades/spring-mvc-angularjs-sample-app): separate builds
* [Integrating A Maven-Backend- With A Nodjs/Grunt-Fronted-Project (juplo)](https://juplo.de/integrating-a-maven-backend-with-a-nodjsgrunt-fronted-project/): unified build on 1 repo in which a submodule actually has its own repo - seems overly complicated though

Separate repos:
* [Making Maven Grunt (addyosmani)](https://addyosmani.com/blog/making-maven-grunt/): Advocates for separate projects even though it details how to setup a unitary project (due to legacy reasons)
* [The case for separating front- and back-end (42)](http://dontpanic.42.nl/2014/10/the-case-for-separating-front-and-back.html?)
* [Six Reasons We Split Front-end and Back-end Code Into Two Git Repositories (quickleft)](https://quickleft.com/blog/six-reasons-we-split-front-end-and-back-end-code-into-two-git-repositories-working-with-github-repositories/)
* [Frontend & Backend: Gotta Keep’em Separated (lostechies)](https://lostechies.com/bradcarleton/2014/03/25/frontend-backend-gotta-keepem-separated/)

