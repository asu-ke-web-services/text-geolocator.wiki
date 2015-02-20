# Documentation: Docker
Docker is the tool that separates/isolates the concerns and pieces of the application. For most of the tasks Docker is interfaced with using Fig, which simplifies the process of setting up and running the individual containers. For more complex features and actions, you may be required to use the Docker CLI directly.

## Fig Commands
- Building containers from the dockerfile `fig build`. Builds are normally required when changes are made to the container's environment
- Creating containers `fig up`. To create and run them in the background use `fig up -d`.
- Starting up the docker containers `fig start [container name]`. The name is optional and omitting it will start all containers.
- Stopping containers `fig stop [container name]`. The name is optional and omitting it will stop all containers.
- Listing the status of running containers `fig ps`
- Show the logs from the containers `fig logs [container name]`. Omitting the name will show the logs for all the containers.
- Running commands inside a docker container `fig run [container name] [command]`

*Note that depending on how Fig was installed and set up on your system, it may require that these commands be run with superuser privileges.*

## Docker commands and scripts
- `docker rm $(sudo docker ps -a -q)` removes all stopped old docker containers
- `docker rmi $(sudo docker images -q --filter "dangling=true")` removes all untagged docker images

*Note docker on most systems will require superuser privileges to run.*

## Additional Resources
For additional help see the online documentation for both tools.
- [Docker documentation pages](https://docs.docker.com/)
- [Fig CLI documentation](http://www.fig.sh/cli.html)