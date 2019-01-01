**Command-line Interface**

If a need arises for a command-line interface, the following steps should work:  

  - If the container is not currently running, start (or restart) the **ewsdocker/debian-netsurf** container;  
  - After the GUI interface is presented, return to the docker _host_ console (where the container was started) and enter the following docker _exec_ command (substitute the name assigned to the container in the **docker run** command for [NetSurf](http://www.netsurf-browser.org/) below:  


    docker exec -it debian-netsurf-9.6.0 /bin/bash  

or  

    docker exec -it debian-netsurf-latest /bin/bash  


  - When the startup has completed, a command prompt (**#**) will be presented.  
  - The default user is **root**, and the default directory will be **/root** (which should have been re-mapped to a docker _host_ folder by the docker _run_ command).  
  -  To exit the command-line interface, type **exit** at the command prompt.  

____  

#### <a name="persisting"></a>Persisting Container Modifications  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  
[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-netsurf/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-netsurf/wiki/DockerTags)  
