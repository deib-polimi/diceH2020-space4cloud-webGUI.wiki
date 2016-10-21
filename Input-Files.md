This page shows examples of all the input files needed
to provide relevant data to D-SPACE4Cloud.


## Main Files

The files in this section are needed to solve every scenario,
both private and public clouds.


### Job Profiles

    {
      "R1": {
        "Amazon": {
          "large": {
            "cm": 4,
            "cr": 4,
            "mavg": 23840,
            "mmax": 30723,
            "nm": 4,
            "nr": 4,
            "ravg": 2352,
            "rmax": 2841,
            "sh1max": 0,
            "shtypavg": 5381,
            "shtypmax": 6501
          },
          "xlarge": {
            "cm": 8,
            "cr": 8,
            "mavg": 28640,
            "mmax": 35523,
            "nm": 4,
            "nr": 4,
            "ravg": 2022,
            "rmax": 2511,
            "sh1max": 0,
            "shtypavg": 4626,
            "shtypmax": 5746
          }
        }
      },
      "R2": {
        "Amazon": {
          "large": {
            "cm": 4,
            "cr": 4,
            "mavg": 26624,
            "mmax": 39586,
            "nm": 144,
            "nr": 151,
            "ravg": 2981,
            "rmax": 4509,
            "sh1max": 0,
            "shtypavg": 6821,
            "shtypmax": 10316
          },
          "medium": {
            "cm": 2,
            "cr": 2,
            "mavg": 21024,
            "mmax": 33986,
            "nm": 144,
            "nr": 151,
            "ravg": 3408,
            "rmax": 4936,
            "sh1max": 0,
            "shtypavg": 7799,
            "shtypmax": 11294
          }
        }
      }
    }

This is the main input file.
It collects all the relevant profiles, organised by application
class and by provider.
For all the class-provider combinations, the JSON has a map from
VM type to job profile, since computational capabilities affect
the obtained performance.
In the example file, we have the R1 and R2 queries, with the
profiles obtained on different Amazon EC2 instances.


### Class Parameters

    {
      "R1": {
        "d": 3600000,
        "hlow": 7,
        "hup": 10,
        "penalty": 35,
        "m": 2,
        "think": 10000,
        "v": 1
      },
      "R2": {
        "d": 3600000,
        "hlow": 7,
        "hup": 10,
        "penalty": 28,
        "m": 4,
        "think": 10000,
        "v": 2
      }
    }

This listing contains parameters characterising each application
class, specifically those related to QoS.
In the example JSON you can read the deadline `d`, the penalty
associated to the rejection of one job, the expected (`hup`)
and minimal (`hlow`) required concurrency level, in addition
to the requirements in terms of CPUs (`v`) and RAM (`m`) of each container.


### Replayer Files

When using JMT as underlying simulation engine, you should also
provide text files containing lists of task durations, one for
mappers and one for reducers.


## Public Cloud

    {
      "R1": {
        "Amazon": {
          "large": {
            "r": 10
          },
          "xlarge": {
            "r": 4
          }
        }
      },
      "R2": {
        "Amazon": {
          "large": {
            "r": 16
          },
          "medium": {
            "r": 32
          }
        }
      }
    }

When solving a public cloud problem, this file is used to
provide the number of available reserved instances `r`,
organised by provider and type.


## Private Cloud

The files shown in this section are needed when solving
private cloud problems.


### Virtual Machines Characteristics

    {
      "large": {
        "core": 2,
        "cost": 0.40,
        "memory": 2,
        "provider": "inHouse"
      },
      "medium": {
        "core": 1,
        "cost": 0.22,
        "memory": 1,
        "provider": "inHouse"
      },
      "xlarge": {
        "core": 4,
        "cost": 0.75,
        "memory": 4,
        "provider": "inHouse"
      }
    }

This file defines the number of vCPUs (`core`) and the
amount of RAM (`memory`) needed for each type of virtual machine.
Such information is not provided by the user in public
cloud scenarios, since the back end has an embedded database
with data for the instances offered by the major providers.
Further, this file provides the `cost` for running one such
virtual machine for a time unit.


### Private Cloud Parameters

    {
      "e": 0.1789,
      "m": 16,
      "n": 7,
      "v": 8
    }

This file lists the parameters characterising the homogeneous nodes
that compose the physical cluster: in particular, the example cluster
features `n` homogeneous nodes with `v` CPUs, `m` GB RAM,
and an hourly cost `e`.
