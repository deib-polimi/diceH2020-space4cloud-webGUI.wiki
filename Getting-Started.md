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