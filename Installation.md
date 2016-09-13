This page provides installation instruction for the D-SPACE4Cloud front end.


## Downloading the Binary

In order to download a D-SPACE4Cloud front end pre-built binary,
look for the latest release in the
[Releases](https://github.com/dice-project/DICE-Optimisation-Front-End/releases)
page.
There you will find a relocatable jar file ready for download.


## Configuration

Below you can find an example configuration file for the front end.
The ports listed in the front end `launcher.ports` property must be those
configured in the back end configuration files as `server.port`.
Currently you can use multiple back ends at once,
provided they are deployed on the same server.
In addition, it is possible to configure the front end to send a
notification email to a list of recipients when major events
occur, for instance when a batch of optimisations completes.

    launcher.instance-dir = instances
    launcher.txt-dir = instances
    launcher.sol-instance-dir = solInstances
    launcher.result-dir = results
    launcher.address = your.back.end.server.org
    launcher.ports = 8081,8082
    
    server.port = ${port:8080}
    logging.file = logLauncher.txt
    
    spring.mail.username = name.surname@gmail.com
    spring.mail.password = clear-text-password
    spring.mail.host = smtp.gmail.com
    spring.mail.port = 587
    email.enabled = true
    email.recipients = name.surname@gmail.com,your.boss@gmail.com


## Running the Front End

Create a folder to host the web service, copy over the
relocatable jar file you [built](#building),
and add a property file, as explained in
[Configuration](#configuration).
As soon as your configuration is in place, you can launch the
front end with `java -jar <filename.jar>`.
Most likely, you should consider using `nohup`, GNU Screen, or similar software,
in order to have the web service survive your session.