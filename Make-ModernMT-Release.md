# Update version number

* In the root POM file `src/pom.xml` replace `<version>` and `properties/<mmt.version>` tags value with the new version number.
* For every `pom.xml`, replace the `<version>` tag value in the `<parent>` node with the new version number.

# Create Docker image

From the `docker` folder of ModernMT, launch the build:
```bash
MMT_VERSION=<mmt-version>  # i.e. "v4.0"
sudo docker build --no-cache --build-arg MMT_VERSION=master --tag modernmt/master:${MMT_VERSION} --tag modernmt/master:latest .

# See the images just created
sudo docker image ls
```

Finally publish the created images to DockerHub:
```bash
sudo docker push modernmt/master:${MMT_VERSION}
sudo docker push modernmt/master:latest
```

# Test the release

Just lunch the docker container and then run tests in it:
```bash
sudo docker run --runtime=nvidia -v $MMT_HOME/test:/opt/mmt/test --rm -it modernmt/master:${MMT_VERSION} bash
$ python3 test
```

# Create binary archive

Start the docker image just created:
```bash
sudo docker run -v /tmp/:/tmp/ --rm -it modernmt/master:${MMT_VERSION} bash
```

From within the container pack the release folder:
```bash
pushd /opt/
tar -cvzf /tmp/mmt-XXX-ubuntu.tar.gz mmt
popd
```

Just `exit` the container and the archive is available in the system temp folder `/tmp/`.