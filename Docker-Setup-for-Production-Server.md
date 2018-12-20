Docker images are provided to test and deploy Reimbursinator front and back end services using nginx and gunicorn.

# Setup

First install Docker (or Docker Toolkit) and clone the repository. Open a Docker terminal.

### Building image (front or back)

Enter the directory containing `Dockerfile`, and build a docker image with a useful tag like 'reimbursinator-front'.

`docker build -t reimbursinator-front .`

### Starting Container

Start the container in background, forwarding ports, and mounting the html directory to serve content.

In the case of the frontend:

`docker run -d -p 80:80 reimbursinator-front`

### Stopping Container

To stop the container:

`docker stop <container_instance> bash`

### Cleanup/removal of Images

Get a list of images.

`docker image ls`

Remove an image.

`docker rmi <image_hex>`

Some images may need `-f` to force removal.

# Testing

To get ip of docker for testing in a browser:

`docker-machine ip`

Open the ip addres in a browser to access the front page.

### Troubleshooting

To start a bash shell inside a running container, first find the container's unique name with:

`docker container ls`

Then run bash inside the container.

`docker exec -ti <container_instance> bash`