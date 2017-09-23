We're currently working on integrating the [Elastic](Elastic) stack using Docker!

### Description
From https://www.docker.com/what-docker:
> Docker is the world’s leading software container platform. Developers use Docker to eliminate “works on my machine” problems when collaborating on code with co-workers. Operators use Docker to run and manage apps side-by-side in isolated containers to get better compute density. Enterprises use Docker to build agile software delivery pipelines to ship new features faster, more securely and with confidence for both Linux, Windows Server, and Linux-on-mainframe apps.

### Images
To maintain a high level of stability, reliability, and support, our Elastic Docker images are based on the Docker images provided by Elastic.co.  Their Docker images are built on CentOS 7: https://www.elastic.co/blog/docker-base-centos7

To leverage a common core OS layer, all of our Docker images are then built on CentOS 7.

### Download
Our Docker images are stored on Docker Hub:
https://hub.docker.com/u/securityonionsolutions/

If you download our 14.04.5.3 (or newer) ISO image, the Docker engine and these Docker images are baked right into the ISO image.

If you instead use another ISO image, you will install the securityonion-elastic package and will then run `sudo so-elastic-download` which will install the Docker engine and then download the Docker images from Docker Hub.

### Update
Our `soup` utility for installing updates now includes support for updating Docker images.

### Security
To prevent tampering, our Docker images are signed using Docker Notary:
https://docs.docker.com/notary/getting_started/

Any time we push an image to Docker Hub, we explicitly set `--disable-content-trust=false` to sign the image using Docker Notary.

Any time we download an image from Docker Hub, we also explicitly set `--disable-content-trust=false` to verify that signature using Docker Notary.