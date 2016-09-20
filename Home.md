#ERA Toolbox Wiki

##Description

The ERP Reliability Analysis (ERA) toolbox is an open-source Matlab program that uses generalizability (G) theory to evaluate the reliability of ERP data. The purpose of the toolbox is to characterize the dependability (G-theory analog of reliability) of ERP scores to facilitate their calculation on a study-by-study basis and increase the reporting of these estimates. 

The ERA toolbox provides information about the minimum number of trials needed for dependable ERP scores and describes the overall dependability of ERP estimates. All information provided by the ERA toolbox is stratified by group and condition to allow the user to directly compare dependability (e.g., a particular group may require more trials to achieve an acceptable level of dependability than another group).

Instructions for downloading the toolbox can be found [[here|Getting Started]].

###Why another toolbox?

Reliability is a property of scores (the data in hand), not a property of measures. This means that P3, error-related negativity (ERN), late positive potential (LPP), (insert your favorite ERP component here) is not reliable in some "universal" sense [(Clayson and Miller, in press)](http://www.sciencedirect.com/science/article/pii/S0167876016306973). Since reliability is context dependent, demonstrating the reliability of LPP scores in undergraduates at UCLA does not mean LPP scores recorded from children in New York can be assumed to be reliable. Measurement reliability needs to be demonstrated on a population-by-population, study-by-study, component-by-component basis.

The purpose of the ERA toolbox is to facilitate the calculation of dependability estimates to characterize observed ERP scores. ERP psychometric studies have been useful in suggesting cutoffs and characterizing the overall reliability of ERP components in those studies. When designing a study, that information can help guide decisions about, for example, the number of trials to present to a participant. However, if the observed data have more trials those recommended cutoffs, that does not mean that the data are necessarily reliable. ERP score reliability cannot be inferred from trial counts, despite that trial counts and reliability are certainly related.

My hope is that the ERA toolbox will make it easier to demonstrate the reliability of ERP scores on a study-by-study basis.

Mismeasurement of ERPs leads to misunderstood phenomena and mistaken conclusions. Poor ERP score reliability from mismeasurement compromises validity. Improving ERP measurement, by ensuring score reliability, can improve our trust of the inferences drawn from observed scores and the likelihood of our findings replicating. 

##Citations

The formulas implemented in the ERA Toolbox were developed by Scott A Baldwin. Information about the formulas can be found in the following [paper](http://onlinelibrary.wiley.com/doi/10.1111/psyp.12401/abstract):

Baldwin, S. A., Larson, M. J., & Clayson, P. E. (2015). The dependability of electrophysiological measurements of performance monitoring in a clinical sample: A generalizability and decision analysis of the ERN and Pe. _Psychophysiology_, _52_, 790-800. doi: 10.1111/psyp.12401

The toolbox can be cited using the following reference:

Clayson, P. E., & Miller, G. A. (under review). ERP Reliability Analysis (ERA) Toolbox: An Open-Source Toolbox for Analyzing the Reliability of Event-Related Brain Potentials.

&nbsp; 

##License

Copyright (C) 2016 Peter E. Clayson

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program ([gpl.txt](https://github.com/peclayson/ERA_Toolbox/blob/master/gpl.txt)). If not, see [http://www.gnu.org/licenses/](http://www.gnu.org/licenses/).
