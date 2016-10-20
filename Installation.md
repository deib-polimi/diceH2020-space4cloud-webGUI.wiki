This page provides installation instruction for the D-SPACE4Cloud front end.


## Downloading the Binary

In order to download a D-SPACE4Cloud front end pre-built binary,
look for the latest release in the
[Releases](https://github.com/dice-project/DICE-Optimisation-Front-End/releases)
page.
There you will find a relocatable jar file ready for download.


## Configuration

Below you can find an example configuration file for the front end.
You should save a file named `application.properties` in the directory
where you run the front end and fill it with your settings.

The ports listed in the front end `launcher.ports` property must be those
configured in the back end configuration files as `server.port`.
Currently you can use multiple back ends at once,
provided they are reachable at the same `launcher.address`.
Further, there is no need to deploy both the front and back ends
on the same machine.
`launcher.sol-instance-dir` allows to configure the
directory where the front end stores the user uploaded files,
whilst `launcher.result-dir` is the path where it stores
the results retrieved from the back end.

    launcher.sol-instance-dir = solInstances
    launcher.result-dir = results
    launcher.address = your.back.end.server.org
    launcher.ports = 8081,8082
    
    server.port = ${port:8080}
    logging.file = logLauncher.txt


## Running the Front End

Create a folder to host the web service, copy over the
relocatable jar file you downloaded,
and add a property file, as explained in
[Configuration](#configuration).
As soon as your configuration is in place, you can launch the
front end with `java -jar <filename.jar>`.
Most likely, you should consider using `nohup`, GNU Screen, or similar software,
in order to have the web service survive your session.