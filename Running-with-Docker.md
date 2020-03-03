The easiest way to run is using Docker. Please install docker for your platform. This guide assumes you are on windows and makes references to shell scripts to do some behind the scenes setup. If you intend to run on Windows please open an issue and I'll be glad to provide with windows scripts to do the same.

```bash
$ git clone https://github.com/faisalthaheem/simanno
$ cd simanno
$ ./setup.sh
$ ./run.sh
```

Open your browser to http://localhost:8181 and you're good to go.
Note however the following important points
1. To stop and make configuration changes you need to shutdown, use `docker-compose down` command to stop services.
1. Update the labels in conf/ws/imanno.yaml
1. Copy your images to data/images
1. Application data is stored outside of container, so restarting and updating will not affect your work.

You're good to start annotating images, issue `./run.sh` again to start the services.
