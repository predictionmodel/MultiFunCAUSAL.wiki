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



A typical MultiFun-CAUSAL workflow consists of the following three steps:

Step 1: MultiFun, including

 (i) leveraging functional annotations with a classification to predict the prior causal probabilities for each omics layer;

(ii) integrating the prior causal probability from multi-omics to derive MultiFun using two multi-omics integration strategies: MAX and MKL. 

Step 2: MultiFun-CAU, including identifying potential causal SNPs from functionally informed fine mapping.

Step 3: MultiFun-PRS, including constructing MultiFun-PRS using putative causal SNPs.

