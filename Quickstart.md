Prerequisites:
* JDK 17+
* Maven 3.8.1+
* SonarQube [6.3, 10.4.1]
* sonar-scanner-cli-4.7.0.2747+

# Setup SonarQube
## Prepare the xinfo plugin
Clone

```
git clone https://github.com/tgmz/sonar-xinfo-plugin.git
cd sonar-xinfo-plugin
```

Look for the required version

```
$ git tag
Sonar-API-10.4.1
Sonar-API-10.3
Sonar-API-6.3
Sonar-API-6.7
Sonar-API-7.1
Sonar-API-7.9.6
Sonar-API-8.9.10
Sonar-API-9.9
...
```

If the desired version doesn't show up
* take the nearest lower one. Higher versions will cause the SonarQube server to stop.
* except for SonarQube 10.4.0: Use version 10.4.1 instead

```
git checkout tags/<desired version> -b <arbitrary branch name>
```

Build the plugin

``mvn install``

## Install the plugin
Copy the plugin to the SonarQube extensions folder

``cp sonar-xinfo-plugin/target/sonar-xinfo-plugin-<version>.jar <sonar-root>/extensions/plugins``

Restart SonarQube

# Test
``cd examples``

If your server doesn't run on the default address http://localhost:9000, edit sonar-project.properties and add a line

``sonar.host.url=<your SonarQube server URL>`` 

Run sonar-scanner 

``<sonar-scanner-root>/bin/sonar-scanner``

Open ``<your SonarQube server URL>`` and look for project "Example". Project should contain one code smell "xinfo-pli:IBM1316I: END label is not a label on any open group."
