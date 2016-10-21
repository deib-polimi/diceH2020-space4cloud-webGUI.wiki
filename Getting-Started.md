This page provides a walkthrough to get started using the DICE Optimisation tool.


## Installation

First of all, you should install both this [[front end|Installation]]
and the associated
[back end](https://github.com/dice-project/DICE-Optimisation-Back-End).
Both should be configured according to the directions available
in the respective wikis.


## Input Files

In order to run the optimisation algorithms you need the relevant data files.
Refer to the [[Input Files|Input Files]] page for guidance.


![Web GUI, main page](https://github.com/dice-project/DICE-Optimisation-Front-End/blob/master/doc/main.png?raw=true)
**Figure 1:** Web GUI, main page

## Usage

Launch your browser and type in the address where your front end instance
can be accessed.
Figure 1 shows the home page where you will land.
The small button at the bottom of the page shows the status of all the
configured back ends.
On the other hand, the four large tiles allow for data input to start
the available analyses, in the upper row, and for results retrieval,
in the lower row.
The columns, instead, set apart private from public cloud scenarios.
Clicking on either of the analysis tiles brings up a choice among
possible alternatives, each provided with an explanation of the
relevant scenario.
Figure 2 shows, e.g., the alternatives available for public cloud analyses.

![Web GUI, public cloud scenarios](https://github.com/dice-project/DICE-Optimisation-Front-End/blob/master/doc/public-scenarios.png?raw=true)
**Figure 2:** Public cloud scenarios

After choosing the analysis of interest, you will be prompted to provide
the needed data files.
For an example, see Figure 3.
The dropdown list allows to choose between two alternative mathematical
programming models to enforce the capacity constraint in private clouds.
In the "Select a folder:" field you should, instead, point to the
directory containing all the input files.

![Web GUI, data input](https://github.com/dice-project/DICE-Optimisation-Front-End/blob/master/doc/submission-page.png?raw=true)
**Figure 3:** Data input

As soon as the experiment is launched, the associated record populates
the results page, shown in Figure 4.
Every record shows a unique identifier, date and time of submission,
the configured accuracy,
the overall number of runs involved and the number of completions,
plus a status icon that highlights with a red signal experiments
that went amiss.
In addition to this data, there are icons to retrieve the input files
and the results, as well as to discard a record or to restart
an experiment.

![Web GUI, results page](https://github.com/dice-project/DICE-Optimisation-Front-End/blob/master/doc/results-page.png?raw=true)
**Figure 4:** Results page


## Example

An example set of input files is provided within this repository, inside the
`doc` folder.
It is a small application that should be optimised in a private cloud
with admission control.
The following is the main JSON file, including all the needed contributes:

    {
      "id": "example",
      "mapJobProfile": {
        "WC": {
          "inHouse": {
            "large": {
              "cm": 8,
              "cr": 8,
              "mavg": 30279,
              "mmax": 89420,
              "nm": 15,
              "nr": 20,
              "ravg": 1408,
              "rmax": 4367,
              "sh1max": 0,
              "shtypmax": 2873,
              "shtypavg": 829
            },
            "medium": {
              "cm": 4,
              "cr": 4,
              "mavg": 21682,
              "mmax": 63076,
              "nm": 15,
              "nr": 20,
              "ravg": 2631,
              "rmax": 8322,
              "sh1max": 0,
              "shtypmax": 8571,
              "shtypavg": 1988
            }
          }
        }
      },
      "mapClassParameters": {
        "WC": {
          "penalty": 13,
          "think": 10000,
          "m": 1,
          "v": 1,
          "hlow": 8,
          "hup": 10,
          "d": 600000
        }
      },
      "privateCloudParameters": {
        "n": 10,
        "e": 1.492,
        "v": 12,
        "m": 64
      },
      "mapVMConfigurations": {
        "large": {
          "core": 4,
          "memory": 4,
          "provider": "inHouse",
          "cost": 0.45
        },
        "medium": {
          "core": 2,
          "memory": 2,
          "provider": "inHouse",
          "cost": 0.256
        }
      }
    }
**Listing 1:** Example input JSON

The input file in Listing 1 features one application class, WC,
that should support ten concurrent users.
The application has two alternative profiles, depending on the
VM instance type that hosts it.
Such alternative VMs are described in the map of VM configurations.
Furthermore, the input file defines the parameters relevant
to QoS constraints and the composition of the in house cluster.

In order to run the example, download the content of the
[`example/input`](https://github.com/dice-project/DICE-Optimisation-Front-End/tree/master/doc/example/input)
directory available inside `doc`.
Then, from the home page (Figure 1), select "Private Cloud Analysis"
and "Admission Control".
As shown in Figure 3, point the browser to the location where you
downloaded the example input files and submit the optimisation.
The instance will populate the results page right after submission and
after a short wait it will show as completed, with a green tick.
You can, at this point, download the solution JSON, shown in Listing 2.

    {
      "cost": 1.792,
      "evaluated": true,
      "id": "example",
      "lstPhases": [
        {
          "duration": 66402,
          "id": "INIT_SOLUTION"
        },
        {
          "duration": 821352,
          "id": "OPTIMIZATION"
        }
      ],
      "lstSolutions": [
        {
          "changed": true,
          "cost": 1.792,
          "deltaBar": 0.256,
          "duration": 532005.4200542,
          "error": false,
          "feasible": true,
          "job": {
            "d": 600000.0,
            "hlow": 8,
            "hup": 10,
            "id": "WC",
            "job_penalty": 13.0,
            "m": 1.0,
            "think": 10000.0,
            "v": 1.0
          },
          "numCores": 2.0,
          "numOnDemandVM": 7,
          "numReservedVM": 0,
          "numSpotVM": 0,
          "numberContainers": 14,
          "numberUsers": 10,
          "numberVM": 7,
          "parentID": "example",
          "pos": 0,
          "profile": {
            "cm": 4,
            "cr": 4,
            "mavg": 21682.0,
            "mmax": 63076.0,
            "nm": 15,
            "nr": 20,
            "ravg": 2631.0,
            "rmax": 8322.0,
            "sh1max": 0.0,
            "shtypavg": 1988.0,
            "shtypmax": 8571.0
          },
          "rhoBar": 0.0,
          "sigmaBar": 0.0,
          "typeVMselected": {
            "eta": 0.0,
            "id": "medium",
            "r": 0
          }
        }
      ],
      "privateCloudParameters": {
        "e": 1.492,
        "m": 64.0,
        "n": 10,
        "v": 12.0
      }
    }
**Listing 2:** Example solution JSON

The solution JSON in Listing 2 reports only the parameters for the chosen
instance type, both in terms of VM configuration and if job profile.
The `"cost"` field shows the overall hourly cost of the solution,
`"lstPhases"` collects the durations in milliseconds of the phases
of the optimisation procedure, whilst `"lstSolutions"` lists
the final simulated `"duration"` and the number of VMs needed to
support the workload, saved in the field `"numberVM"`.
