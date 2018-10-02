# Update version number

* In the root POM file `src/pom.xml` replace `<version>` and `properties/<mmt.version>` tags value with the new version number.
* For every `pom.xml`, replace the `<version>` tag value in the `<parent>` node with the new version number.
* Update the version number in the `ADD` directive in the `Dockerfile`.