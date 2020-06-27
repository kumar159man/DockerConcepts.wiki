# Docker File 
Docker gives us capability to create your own Docker images, and it can be done with the help of Docker Files. A Docker File is a simple text file with instructions on how to build your images.
Sample docker file

`
FROM ubuntu
MAINTAINER user {emailId} 

RUN apt-get update  
RUN apt-get install –y nginx
CMD [“echo”,”Image created”]  
`


