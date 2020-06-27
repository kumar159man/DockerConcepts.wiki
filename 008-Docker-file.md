# Docker File 
Docker gives us capability to create your own Docker images, and it can be done with the help of Docker Files. A Docker File is a simple text file with instructions on how to build your images.
Sample docker file

#This is a sample Image 
`FROM ubuntu  # layer 1
MAINTAINER user <emailId> 

RUN apt-get update  # layer 2
RUN apt-get install –y nginx # layer 3 
CMD [“echo”,”Image created”] # layer 4
`
