A docker file is provided to test and deploy Reimbursinator using a Debian base image, nginx and gunicorn.

## Setup

First install Docker (or Docker Toolkit) and clone the repository.

Enter the root directory, and build docker image with tag 'reimbursinator'.

`docker build -t reimbursinator .`

## Starting server

Start docker container in background.

`docker run -td reimbursinator`

## Testing

To get ip of docker for testing in a browser:

`docker-machine ip`

Open the ip addres in a browser to access the front page.

## Troubleshooting

To start a bash shell inside a running container, first find the container's unique name with:

`docker container ls`

Then run bash inside the container.

`docker exec -ti <container_instance> bash`

## Stopping Server

To stop the container:

`docker stop <container_instance> bash`

## Cleanup/removal of Images

Get a list of images.

`docker image ls`

Remove an image.

`docker rmi <image_hex>`

Some images may need `-f` to force removal.