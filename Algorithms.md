# Algorithms #
This is a list of algorithms that are included in SADL. Each algorithm will learn a model from a training set of timed sequences. These models may be used for sequence based anomaly detection later on.

In the following each algorithm is briefly described and details about the usage and parameters are given.

## Content ##
1. [RTI+](#rti+)

TODO: Add other algorithms

## RTI+ ##
RTI+ (stands for *real-time identification from positive data*) was introduced by Sicco Verwer for learning a Probabilistic Deterministic Real-Time Automaton (PDRTA) from a multi-set of timed sequences. The version of RTI+ used in SADL contains some novel extensions that may increase the accuracy of the resulting PDRTA. Those extensions are described in the following.

### Extensions ###
**Advanced Pooling:** Verwer introduces a pooling technique to eliminate weaknesses of the evidence measures used for learning. This will combine several units, e.g. symbols, into a single one (the pool) if they do not match a certain quality criterion. Hence, the model may be drastically changed for the computation of the evidence measure. The idea of Advanced Pooling is to fill a pool only until it fits the criterion and then use a new pool for the following units. This may enable a computation that is closer to the real model.

**Distribution Analysis:** The evidence measures used by Verwer are not able to detect empty gaps in the intervals of the PDRTA edges that are not covered by sequences in the training set. Those gaps might be especially large at the interval borders since Verwer initially uses intervals with the global minimum and maximum time delay in the training set as borders. Therefore the learned PDRTA may miss anomalies resulting from invalid time delays when it comes to anomaly testing. To remove those critical empty gaps, a statistical analysis of the distribution of used elements in an interval is applied in additionally during the learning process.

For a more detailed description of the extensions for RTI+ see: TODO: Add link to Technical Report

### How to Use ###
RTI+ is triggered by the **`rti+`** command within SADL. Required parameters are:

**`-sig [DOUBLE]`**  The significance value for decision about the evidence measures. The value has to be between `0` and `1`. The higher the significance value the more specific (w.r.t the training set) the learned PDRTA will be. A typical value is `0.05`.

**`-hist [STRING]`**  The histogram bins used for the distribution of the time delays. The String may contain a single integer, e.g. `'4'`, to create number-many quantiles over the training sequences as histogram bins. The histogram bins may also be specified as a sequence of borders formated like `'-b1-b2-...-bn-'` where the global minimum and maximum will be added automatically at the beginning and end of the string.

**`-in [FILE]`**  The file containing the training sequences in a [specified format](). TODO: Add link to format page

**`-out [FILE]`**  The file the resulting model will be written into.

TODO: Add a complete example for executing RTI+

### Optional Parameters ###
Additionally the learning behavior of RTI+ can be influenced with the following optional parameters:

**`-greedy`**  Performs RTI+ within a greedy wrapper that may lead to better models but also increases computation time significantly.

**`-lrt`**  Uses the Likelihood Ratio Test (LRT) as evidence measure during training. This is the default setting.

**`-lrt_adv`**  Uses the Likelihood Ratio Test (LRT) as evidence measure with advanced pooling during training.

**`-naive_lrt`**  Uses a naive version of the Likelihood Ratio Test (LRT) without using the pooling strategy. Therefore it may lead to worse results.

**`-fm`**  Uses the Fisher's Method (FM) as evidence measure during training.

**`-fm_adv`**  Uses the Fisher's Method (FM) as evidence measure with advanced pooling during training.

**`-da_all_border`**  Performs the distribution analysis removing all empty gaps in the border areas of intervals.

**`-da_all`**  Performs the distribution analysis removing all empty gaps in intervals.

**`-da_mad_border`**  Performs the distribution analysis removing empty gaps that are too large after the statistical MAD measure in the border areas of intervals.

**`-da_mad`**  Performs the distribution analysis removing empty gaps that are too large after the statistical MAD measure in intervals.

**`-da_outlier_border`**  Performs the distribution analysis removing empty gaps that are too large after the statistical outlier detection in the border areas of intervals.

**`-da_outlier`**  Performs the distribution analysis removing empty gaps that are too large after the statistical outlier detection in intervals.

**`-bop [STRING]`**  This parameter is for experts only! The String is a tripple over the characters `A` and `O` and defines the boolean operators used in the pooling strategy. `A` stands for the AND operator while `O` stands for the OR operator. The first character in the tripple is used for pooling itself. The second character is used for pool discarding and the third one for calculation interruption. The default setting is `'AAA'`. This parameter does not affect the algorithm when `-naive_lrt` is used.

**`-steps [DIRECTORY]`**  This will create visual images of the PDRTA after each training step in the given directory. This parameter requires a working installation of the graph visualization software [Graphvis](http://www.graphviz.org/).