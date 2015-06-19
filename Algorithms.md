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

**Distribution Analysis:** The evidence measures used by Verwer are not able to detect empty gaps in the intervals of the PDRTA edges that are not covered by sequences in the training set. Those gaps might be especially large at the interval borders since Verwer initially uses intervals with the global minimum and maximum time delay in the training set. 

For a more detailed description of the extensions for RTI+ see: TODO: Add link to Technical Report

### How to Use ###
RTI+ is triggered by the **`rti+`** command within SADL. Required parameters are:

**`-sig [DOUBLE]`**

### Optional Parameters ###
TODO