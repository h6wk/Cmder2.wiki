The Visual Studio Code Dev Containers extension lets you use a container as a full-featured development environment. It allows you to open any folder inside (or mounted into) a container and take advantage of Visual Studio Code's full feature set.

* Ref: https://code.visualstudio.com/docs/devcontainers/containers
* Ref: https://code.visualstudio.com/docs/devcontainers/tutorial
* Great video how to set up a devcontainer environment: https://www.youtube.com/watch?v=SDa3v4Quj7Y


1. Install the extension

Dev Containers
v0.299.0
Microsoft
microsoft.com
Open any folder or repository inside a Docker container and take advantage of Visual Studio Code's full feature set.

2. Ctrl-Shft-P: Dev Containers - New dev container

At the end a new container will be started that mounts a persisten volume (WSJ on Windows) for the project and the VS Code extensions and settings.

----

Other option - keep the project on the baremetal's drive and mount it to the container.

Ref: https://lemariva.com/blog/2020/10/vscode-c-development-and-debugging-containers


