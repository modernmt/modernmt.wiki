# Update version number

* In the root POM file `src/pom.xml` replace `<version>` and `properties/<mmt.version>` tags value with the new version number.
* For every `pom.xml`, replace the `<version>` tag value in the `<parent>` node with the new version number.

# Create Docker image

From the `docker` folder of ModernMT, launch the build:
```bash
MMT_VERSION=<mmt-version>  # i.e. "4.4.2"
./docker-build.sh -m master -v ${MMT_VERSION} --no-cache

# See the images just created
docker image ls
```

Finally publish the created images to DockerHub:
```bash
docker push modernmt/master:v${MMT_VERSION}
docker push modernmt/master:latest
```

# Test the release

Just lunch the docker container and then run tests in it:
```bash
docker run --runtime=nvidia -v $MMT_HOME/test:/opt/mmt/test --rm -it modernmt/master:v${MMT_VERSION} bash
$ python3 test
```

# Create binary archive

Start the docker image just created:
```bash
docker run -v /tmp/:/tmp/ --rm -it modernmt/master:v${MMT_VERSION} bash
```

From within the container pack the release folder:
```bash
pushd /opt/
tar -cvzf /tmp/mmt-XXX-ubuntu.tar.gz mmt
popd
```

Just `exit` the container and the archive is available in the system temp folder `/tmp/`.