# PDMDD_integration
Proteomics Dark Matter Deep Dive Integration Code

The code in this repository is designed to manage the deep dive analysis of a dataset that is stored in another repository.
It includes code to fetch datasets, compute spectrum attributes for a dataset, convert proteomics search engine output into
the PDMDD format, and then integration search results and manual evaluation data into a consensus reference set.

Tools:
- data_fetcher.py: Downloads some or all of the data needed for a particular project/repo
- spectrum_attributes.py: Computes/manages the spectrum attributes for a dataset
- reference_set_integrator.py: Integrates all information from spectrum_attributes, search_submissions, manual_reviews into consensus_reference_set
- converters/: Set of converters of search engine output to PDMDD format for later integration
- converters/convert_pepXML_to_pdmdd.py: Converts TPP pepXML output after PeptideProphet to PDMDD format for later integration
- converters/convert_Casanovo_to_pdmdd.py: Converts Casanovo output after PeptideProphet to PDMDD format for later integration
