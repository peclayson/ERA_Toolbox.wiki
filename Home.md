# ERA Toolbox Wiki

## Description

The ERP Reliability Analysis (ERA) Toolbox is an open-source Matlab program that uses generalizability (G) theory to evaluate the reliability of ERP data. The purpose of the toolbox is to characterize the dependability (G-theory analog of reliability) of ERP scores to facilitate their calculation on a study-by-study basis and increase the reporting of these estimates. 

The ERA Toolbox provides information about the minimum number of trials needed for dependable ERP scores and describes the overall dependability of ERP estimates. All information provided by the ERA Toolbox is stratified by group and condition to allow the user to directly compare dependability (e.g., a particular group may require more trials to achieve an acceptable level of dependability than another group).

Instructions for downloading the toolbox can be found [[here|Getting Started]].

### Why another toolbox?

Reliability is a property of scores (the data in hand), not a property of measures. This means that P3, error-related negativity (ERN), late positive potential (LPP), (insert your favorite ERP component here) is not reliable in some "universal" sense [(Clayson and Miller, 2017b)](http://www.sciencedirect.com/science/article/pii/S0167876016306973). Since reliability is context dependent, demonstrating the reliability of LPP scores in undergraduates at UCLA does not mean LPP scores recorded from children in New York can be assumed to be reliable. Measurement reliability needs to be demonstrated on a population-by-population, study-by-study, component-by-component basis ([Clayson and Miller, 2017b](http://www.sciencedirect.com/science/article/pii/S0167876016306973); [Hajcak, Meyer, and Kotov, 2017](http://psycnet.apa.org/record/2017-18568-001); [Infantolino, Luking, Sauder, Curtin, and Hajcak, 2018](https://www.sciencedirect.com/science/article/pii/S1053811918301125)).

The purpose of the ERA toolbox is to facilitate the calculation of dependability estimates to characterize observed ERP scores. ERP psychometric studies have been useful in suggesting cutoffs and characterizing the overall reliability of ERP components in those studies. When designing a study, that information can help guide decisions about, for example, the number of trials to present to a participant. However, if the observed data have more trials those recommended cutoffs, that does not mean that the data are necessarily reliable [(Clayson and Miller, 2017b)](http://www.sciencedirect.com/science/article/pii/S0167876016306973). ERP score reliability cannot be inferred from trial counts.

My hope is that the ERA Toolbox will make it easier to demonstrate the reliability of ERP scores on a study-by-study basis.  The capability of the toolbox has recently been extended by including estimates of test-retest reliability ([Clayson, Carbine, Baldwin, Olsen, & Larson, 2021](https://www.sciencedirect.com/science/article/pii/S0167876021000064); see also [Carbine, Clayson, Baldwin, LeCheminant, & Larson, 2021](https://www.sciencedirect.com/science/article/pii/S0167876021000738), for a more applied approach), of difference scores ([Clayson, Baldwin, & Larson, 2021](https://onlinelibrary.wiley.com/doi/full/10.1111/psyp.13762)) and estimates of subject-level reliability ([Clayson, Brush, & Hajcak 2020](https://www.sciencedirect.com/science/article/pii/S0167876021001501)). 

Mismeasurement of ERPs leads to misunderstood phenomena and mistaken conclusions. Poor ERP score reliability from mismeasurement compromises validity. Improving ERP measurement, by ensuring score reliability, can improve our trust of the inferences drawn from observed scores and the likelihood of our findings replicating. 

## Citations

The formulas implemented in the ERA Toolbox were developed by Scott A Baldwin. Information about the formulas can be found in [Baldwin, Larson, and Clayson (2015)](http://onlinelibrary.wiley.com/doi/10.1111/psyp.12401/abstract) and [Clayson and Miller (2017a)](http://www.sciencedirect.com/science/article/pii/S016787601630736X). The ERA Toolbox can be cited using the Clayson and Miller [paper](http://www.sciencedirect.com/science/article/pii/S016787601630736X).

Baldwin, S. A., Larson, M. J., & Clayson, P. E. (2015). The dependability of electrophysiological measurements of performance monitoring in a clinical sample: A generalizability and decision analysis of the ERN and Pe. _Psychophysiology_, _52_, 790-800. doi: 10.1111/psyp.12401

Clayson, P. E., & Miller, G. A. (2017a). ERP Reliability Analysis (ERA) Toolbox: An open-source toolbox for analyzing the reliability of event-related brain potentials. _International Journal of Psychophysiology_, _111_, 68-79. doi: 10.1016/j.ijpsycho.2016.10.012

&nbsp; 

## License

Copyright (C) 2016-2021 Peter E. Clayson

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program ([gpl.txt](https://github.com/peclayson/ERA_Toolbox/blob/master/gpl.txt)). If not, see [http://www.gnu.org/licenses/](http://www.gnu.org/licenses/).
