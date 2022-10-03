# What is Docker?

Docker is a container technology: A tool for creating and managing containers.

## What is a Container?

A Container is a standardized unit of software. A package of code and dependencies to run that code. Essentially it is a prepackaged set of code to run your application with little hassle.

The same container always yields the exact same application and execution behavior! No matter where or by who it might be executed.

An easy visualization is a picknick basket. You pack it once with all the necessary things that you need to have a picknick. All the food, utensils and drinks. You can take it anywhere and everything you need is right there.

One advantage of using containers is in the word. They contain instances of software contained within itself. You can adjust each container to specific needs if it is required and they won't effect the others.

Support for containers is built into modern operating systems.

Docker simplifies the creation and management of such containers.

## Why Containers?

Why do we need containers in software development? The question to as is: Why would we want independent , standardized "application packages"?

A Couple of use cases are as follows:
 - we often have different development & production environments. 
 - We want to build and test in exactly the same environment as we later run our app.
 - You can run your code in different versions of languages.
 - Prevents clashing versions of code.

Docker containers can be set up to use specific versions of your code and ensures that the versions are the same between your local and production environments. 

![Untitled Diagram drawio](https://user-images.githubusercontent.com/67701001/193643139-90f04a1d-2330-4679-a88c-87889b3f126b.png)

## Virtual Machine vs Docker:

Can we not solve the same problem with virtual machines?

With a virtual machine, your "virtual" computer is installed on top of your base version of your machine's operating system. Since it is an "encapsulated" system, you do in some way mimic what containers do.

### The Problems with Virtual Machines:
 - Every Virtual Machine is a stand alone machine running on top of your machine.
 - A ton of wasted space and resources consumed.
 - Every instance of a virtual machine install the OS from scratch.

With containers you still have your host OS, we utilize the built in container support. We run the Docker engine on our system. Based on this we can spin up container which contain all libraries, dependencies and tools needed for your application. You can configure each container with a configuration file or image and share that with everyone to ensure you are running the same container.

### The Pro's of Containers:
 - Low Impact on OS.
 - Minimal disc space consumption.
 - Sharing, rebuilding and distribution made easy.
 - Encapsulated apps/environments. 

# Docker Set Up.

It all depends on the OS you run.

Go ahead to the [Docker Doc's](https://www.docker.com/) to see requirements and specifications.

Installation: [Read More](https://docs.docker.com/desktop/install/windows-install/)