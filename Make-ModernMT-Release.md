# Update version number

* In the root POM file `src/pom.xml` replace `<version>` and `properties/<mmt.version>` tags value with the new version number.
* For every `pom.xml`, replace the `<version>` tag value in the `<parent>` node with the new version number.

# Create Docker image

From the `docker` folder of ModernMT, launch the build:
```bash
MMT_VERSION=<mmt-version>  # i.e. "v4.0"
sudo docker build --build-arg MMT_VERSION=${MMT_VERSION} --tag modernmt/master:${MMT_VERSION} --tag modernmt/master:latest .

# See the images just created
sudo docker image ls
```

Finally publish the created images to DockerHub:
```bash
sudo docker push modernmt/master:${MMT_VERSION}
sudo docker push modernmt/master:latest
```