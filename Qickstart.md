# Setup SonarQube
## Prepare the xinfo plugin
Clone

``git clone https://github.com/tgmz/sonar-xinfo-plugin.git``

Look for the required version

```
$ git tag
Sonar-API-10.3
Sonar-API-6.3
Sonar-API-6.7
Sonar-API-7.1
Sonar-API-7.9.6
Sonar-API-8.9.10
Sonar-API-9.9
...
```

If the desired version doesn't show up take the nearest lower one. Higher versions will cause the SonarQube server to stop.

```
cd sonar-xinfo-plugin
git checkout tags/<desired version> -b <arbitrary branch name>
```

Build the plugin

``mv install``

Copy the plugin to the SonarQube extensions folder

``cp target/sonar-xinfo-plugin-<version>.jar <sonar-root>/extensions/plugins``

Restart SonarQube


