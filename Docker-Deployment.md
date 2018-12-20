Docker files are provided to test and deploy Reimbursinator front and back end services using nginx and gunicorn. Versions are based on those available on Debian stretch at the time of coding.

| Tool | Version |
|------|---------|
| Python | 3.5 |
| Django | 1.10.7 |
| nginx | 1.10.3 |
| gunicorn | 19.6.0 |

## Setup

First install Docker (or Docker Toolkit) and clone the repository. Open a Docker terminal and determine the ip of your docker machine.

`docker-machine ip`

Edit the `./app/reimbursinator/settings.py` file and change the `ALLOWED_HOSTS` to match your IP. If this doesn't work, trying to view the page may display an error message with the correct IP.

## Building Container

Enter the root directory of the project with the `docker-compose.yml` file and build the image.

`docker-compose build`

## Starting Container

`docker-compose -d up` to start, or `docker-compose -d --build up` to rebuild then start.

nginx will serve the contents of `/static` on port 8000 and gunicorn will serve django API requests on port 8001.

## Testing

Access the static content at `http://<machine_ip>:8000`.

Access the Django API at `http://<machine_ip>:8001`.

Access Django admin at `http://<machine_ip>:8001/admin`.

## Stopping Container

When you are done, stop the container.

`docker stop <container_instance> bash`

## Rebuilding Image

You can ad the `--build` parameter to a `docker-compose` command to rebuild the image if necessary.

## Troubleshooting

Access container logs to troubleshoot.

`docker-compose logs`

## Cleanup

After building many versions of an image you may have a lot of unused images taking up space. To delete these, get a list of all the images.

`docker image ls`

And make a list of all the untagged images' hex codes. You can them remove them in one command. For example:

`docker rmi 69a10c4178b8 ee40f4e1c6c5 0b3899fd0fe9 01a3913ab51e -f`