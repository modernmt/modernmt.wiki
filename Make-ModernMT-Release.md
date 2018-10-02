# Update version number

* In the root POM file `src/pom.xml` replace `<version>` and `properties/<mmt.version>` tags value with the new version number.
* For every `pom.xml`, replace the `<version>` tag value in the `<parent>` node with the new version number.
* Update the version number in the `ADD` directive in the `Dockerfile`.

# Create Docker image

First copy the binary `mmt-X.Y-ubuntu.tar.gz` in the `docker` folder of ModernMT, then from the same folder launch the build:
```bash
sudo docker build --tag modernmt/master:vX.Y --tag modernmt/master:latest .

# See the images just created
sudo docker image ls
```

Finally publish the created images to DockerHub:
```bash
sudo docker push modernmt/master:vX.Y
sudo docker push modernmt/master:latest
```