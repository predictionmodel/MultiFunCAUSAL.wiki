Welcome to the MultiFunCAUSAL wiki!
# Overview of MultiFun-CAUSAL 



The MultiFun-CAUSAL software supports the following key functionalities:

1. **Estimation of prior causal probabilities** by integrating multi-omics summary statistics with large-scale functional annotation data through the MultiFun-CAUSAL framework.
2. **Functionally informed fine-mapping** using SuSiE to identify potential causal variants.
3. **Construction of polygenic risk scores (PRS)** within and across ancestries by leveraging fine-mapping results and summary statistics via MultiFun-PRS.
4. **Quantification of omics-specific contributions**, where MultiFun additionally provides the relative contribution of each omics layer to the set of potential causal variants for the phenotype of interest.

Detailed instructions for each task can be found on the corresponding wiki pages, accessible via the navigation menu on the right-hand side.

Here's a general overview of the MultiFun-PRS workflow:

# Typical MultiFun-CAUSAL workflow



A typical MultiFun-PRS workflow consists of the following two steps:

Step 1: MultiFun-CAUASL, including

 (i) leverage functional annotations with a classification using summary statistics to predict the prior causal probabilities;

(ii) integrate the prior causal probability across multiple omics layers to generate a unified prior, referred to as MultiFun-CAUSAL. 

Step 2: MultiFun-PRS, including 

(i) identify potential causal SNPs from functionally-informed fine mapping using Multi-CAUSAL prior;

(ii) construct the  polygenic risk score, termed MultiFun-PRS.

