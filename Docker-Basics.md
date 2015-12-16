####  Introduction
Docker is the platform we use to deploy our Shiny applications. Docker is an OS virtualization tool that allows us to package an application and all its dependencies into a standardized unit (called a **Docker container**) independent of system infrastrucutre. 

Docker containers use the linux kernel's resource isolation and namespace facilities to isolate the application's view of the OS. They include the application and its dependencies, but run as an isolated process in userspace on the host OS, only sharing the kernel.

####  Updating Applications
Docker Hub is a public registry that allows us to share images with others. Science IS maintains a public repository that houses images for iNZight-related applications on [Docker Hub] on our behalf.

We can add new images, tags, and meta info on the public repository for our applications on [Docker Hub]. We use Docker's *dynamic matching* feature, meaning any `git push` in the respoitory of interest triggers a new image build request on the Docker Hub side. 


![Docker Tree](https://github.com/iNZightVIT/CAS/blob/master/dev/images/build.png)

For example, if a change is made to the Dockerfile on the `dev` branch of [CAS], changes are pushed back to the remote branch of `dev`, triggering a 'dev'-tagged build for `uoa-inzight-cas` in [Docker Hub]. It is also possible to trigger a manual image build corresponding to `dev`.

Once the build is complete, you can update the corresponding image with the specified tag name in our [Update Platform]. Note that the following hierarchical package structure has been adopted with our Shiny applications.

![iNZight Tree](https://github.com/iNZightVIT/CAS/blob/master/dev/images/inzight.png)

[Docker]:https://www.docker.com/
[Docker Hub]:https://hub.docker.com/u/scienceis/ 
[CAS]:https://github.com/webplumbr/uoa-inzight-cas
[Update Platform]:http://test-pods.auckland.ac.nz/admin

