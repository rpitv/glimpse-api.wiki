It is possible to use WebStorm to develop Glimpse without any additional work beyond that in the [`README.md`](https://github.com/rpitv/glimpse-api/blob/master/README.md), however you can take steps to better integrate the project into your IDE, allowing you to use tools such as the built-in IDE debugger.

You should read the articles linked below for basic instructions on how to set up Docker in WebStorm. You can use Docker / Docker Compose run configurations to boot your Docker containers, however they will be booted completely detached from the IDE. 

If you want to be able to use the IDE's tools such as the Debugger, you can set up a Node.js run configuration with the interpreter set to the Node interpreter in the Docker container. The program will execute within the Docker container, however it will essentially use the file system of the host machine. As a result, you will need to make sure your `node_modules` folder is populated. If your host machine is a different OS/arch than the Docker container (e.g. Windows), you may need to boot up the container normally and copy the `node_modules` folder to the host first.

Once you've copied the `node_modules` folder, if you want nodemon to auto-restart the program on file changes, you will need to add this line to the Node parameters of the run configuration: `./node_modules/.bin/nodemon -L --inspect=0.0.0.0:5858`

## Sample Run Configurations

Click to expand.

<a href="https://i.imgur.com/G9VnGAJ.png"><img src="https://i.imgur.com/G9VnGAJ.png" width="400px"></a>
<a href="https://i.imgur.com/FajhcYp.png"><img src="https://i.imgur.com/FajhcYp.png" width="400px"></a>
<a href="https://i.imgur.com/inbAgLY.png"><img src="https://i.imgur.com/inbAgLY.png" width="400px"></a>

## Read More
- [Docker - Help | WebStorm](https://www.jetbrains.com/help/webstorm/docker.html)
- [WebStorm 2019.1 EAP #7: run Node.js using Docker Compose, Recent Locations popup](https://blog.jetbrains.com/webstorm/2019/03/webstorm-2019-1-eap-7/)
- [Node.js with Docker - Help | WebStorm](https://www.jetbrains.com/help/webstorm/node-with-docker.html)
- [Run/Debug Configuration: Attach to Node.js/Chrome](https://www.jetbrains.com/help/webstorm/run-debug-configuration-node-js-remote-debug.html)