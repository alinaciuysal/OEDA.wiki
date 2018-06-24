This page shows how one can use OEDA to optimize CrowdNav, a complex traffic navigation scenario. 

The results of this evaluation have been published on a [separate research paper](http://www4.in.tum.de/~gerostat/pubs/2018-Gerostathopoulos-SEAMS18.pdf)--for more details you can either read the paper or check directly the [online Appendix](https://github.com/Starofall/RTX/tree/seams18) accompanying the paper.

In the rest of this page, we will explain how to use OEDA on performing experiments for optimizing CrowdNav.

## Preliminaries 
* Download and install OEDA from [ecsa18 branch](https://github.com/alinaciuysal/OEDA/tree/ecsa18)
* Download and install CrowdNav from [oeda branch](https://github.com/alinaciuysal/CrowdNav/tree/oeda)

## Step-by-step Instructions

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/create_target_system.PNG)<!-- .element height="100%" width="100%" -->
* Navigate to Target Systems section and click 'Create Target System' button

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/select_crowdnav.png)<!-- .element height="100%" width="100%" -->
* Select CrowdNav from pop-up 

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/selection_of_changeable_variables.PNG)<!-- .element height="100%" width="100%" -->
* Select data types and changeable variables to be used, and click 'Use Configuration' button

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/provide_sample_size_for_crowdnav.PNG)<!-- .element height="100%" width="100%" -->
* Provide number of samples to be ignored before each experiment stage and examine min, max, and default values of experiment variables (change if you wish), and click 'Save Target System' button

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/create_experiment.PNG)<!-- .element height="100%" width="100%" -->
* Navigate to Experiments section and click 'Create Experiment' button

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/main_experiment_page.PNG)<!-- .element height="100%" width="100%" -->
* Select CrowdNav as target system and provide an experiment name as well as data type to be considered for experimentation steps

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/variables_for_step.PNG)<!-- .element height="100%" width="100%" -->
* Provide desired values for Analysis of Variance step, Bayesian Optimization step, and t-test step, then click 'Save Experiment' button in top-right of this page

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/experiment_list_after_creation.png)<!-- .element height="100%" width="100%" -->
* You will be redirected to the page where you can see current & already-finished experiments. Select newly-created experiment to see its process

### ![](https://github.com/alinaciuysal/OEDA/blob/master/Media/running_experiment_results.png)<!-- .element height="100%" width="100%" -->
* In this page, you can see current status of experiment and its steps as well as scatter plots and histogram that are updated in real-time
