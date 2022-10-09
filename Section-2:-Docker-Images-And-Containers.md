As we know we have containers with Docker, however, we also have images.

To Recap: a container is a running unit of software, you run the container in the end. It is a small package that contains your app and it's environment that you need to run it.

## What is an image?

The image contains the tools/code for you to run the project. We use an image to specify how the code needs to be run. You can create an image once and then run multiple containers based off of that image.

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/67701001/194748111-bcb7ea36-cdec-4a63-b4c4-dbe34431e7f5.png)

## Finding/Creating an Image:

- We can use an image from the internet([Docker Hub](https://hub.docker.com/)) or from a colleague. 
- We also create our own image

To use an image from Docker Hub, navigate to any folder of your choosing and open your CMD and type the following command
```
docker run node
```

To ensure that this container has been created you can run the following command.
```
docker ps -a
```

To expose an interactive session run the following command:
```
docker run -it node
```

Once you are here you can run basic node commands. Node is still running in the container however it is now exposed to us.

Images are used behind the scenes to hold all the logic a container needs and then we run an image toe create instances of it.

You can have more than one container running off of one image at the same time.