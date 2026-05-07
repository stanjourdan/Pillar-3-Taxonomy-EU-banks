# Pillar 3 & taxonomy disclosures of European banks (Q2 2024) - dataset notes	
	
## Overview 

This dataset contains a restricted selection of bank-level ESG disclosure data extracted from the Pillar 3 reporting exercises (June 2024) of 47 major Eurozone banks supervised under the SSM. This dataset was compiled tfor the purpose of estimating the feasibility and implications of the introduction of green structural refinancing operations by the ECB based on the EU Taxonomy.

## Data Scope
Sample: 47 systemically significant banks directly supervised by the ECB's Single Supervisory Mechanism (SSM), representing ~70% of EU banking assets.   Pillar 3 Templates Used: Table 1 (Banking book climate change mitigation) for NACE breakdown corporate exposures and Table 7 (Mitigation actions) for exposures to households (renovation loans, auto loans, mortgages). 

The complete set of source files is available under a ZIP file in the Zenodo repository: https://zenodo.org/doi/10.5281/zenodo.20070646

## Period covered

Q2 2024 Retail exposures (renovations loans,  auto loans, mortgages) also include data from 2023-Q4/

## Citation

If you use this work, please reference it:

Jourdan, S. (2025) In everyone’s interest: How the ECB can  support the energy transition with green interest rates. WWF-EU. Available at: https://wwfeu.awsassets.panda.org/downloads/in-everyones-interest-december-2025.pdf
	
## Key Variables
	
- Bank name   :   Official long name as referend to in SSM list
- Bank_code   :   Shortened name for convenience
- LEI_code    :   Legal Entity Identifier (LEI)
- Template_column :   column number as specified under EBA template for ESG Disclosure
- Sector_name	NACE    :   sector name as in NACE v2.1
- Excluded_PAB    :   Of which exposures towards companies excluded from EU Paris-aligned Benchmarks
- GHG_Emissions   :   Total GHG financed emissions (scope 1, scope 2 and scope 3 emissions of the counterparty) (in tons of CO2 equivalent)
- Avg_Maturity    :   average maturity
- Asset_class :   Category of asset (only available for exposures to households)
- Taxonomy_Eligible   :   Eligible to the EU Taxonomy but not necessarily alligned with technical screening criteria
- Taxonomy_aligned    :   Assets aligned with the EU Taxonomy regulation (=environmentally sustainable)
- Gross_carrying  :   gross carrying amount


## Contact  

For any question or enquiry: contact@stanislasjourdan.eu
	
	
