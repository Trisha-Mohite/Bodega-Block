# Bodega Block
### Mapping Cultural Signals and Business Pressure Among New York City's Bodegas

**Author:** Trisha S. Mohite  
**Program:** MS Data Visualization, Parsons School of Design  
**Date:** December 2026

---

## Project Overview

Bodegas are an important part of New York City's neighbourhood landscape, but there is no single comprehensive database that identifies them.

**Bodega Block** combines public licensing, business-name, and geographic data to build a working database of New York City's bodegas and explore two central questions:

1. Where do stores with shared cultural signals in their business names cluster geographically?
2. Which stores show signs of greater business pressure based on liquor-license timing and nearby competition?

The project uses observable business and location information to identify likely bodegas, examine name-based cultural patterns, and develop a transparent pressure indicator.

The analysis deliberately separates a store's classification as a bodega from its pressure score. A store is not considered more vulnerable simply because it is a bodega.

## Key Findings

- **10,932** geocoded food-license stores in the final database.
- **5,371** stores identified as likely bodegas:
  - 1,686 High-confidence
  - 3,685 Medium-confidence
- **10,092** stores classified as independent businesses.
- **616** stores identified with name-based cultural signals across the full database, including 201 bodegas.
- **6 geographic clusters** identified, containing 26 culturally tagged bodegas across four cultural categories.
- **2,670** stores had exact or strong verified liquor-license matches.
- **247** verified liquor licenses were expired or expiring within 90 days.

These findings describe the available data snapshot, not the full population of bodegas or cultural communities in New York City.

---

## Data Sources

The project combines four publicly available datasets. The raw source files used in the analysis were downloaded in late November 2026 and retained unchanged.

| Dataset | Records | Purpose |
|---|---:|---|
| NYC DCWP Active Food Store Licenses | 11,159 | Base dataset containing business names, owner/entity names, addresses, boroughs, ZIP codes, square footage, and location information. |
| New York State Liquor Authority (NYSLA) | 11,282 | Identifying grocery-class beer licenses and examining liquor-license expiration dates. |
| NYC Department of Health Restaurant Inspections | 200,000 | Tested as a possible business-level cross-check; excluded from the final database and pressure score due to limited verified matches. |
| OpenStreetMap (OSM) Convenience Stores | 2,708 | Independent geographic and business-name cross-check for convenience-store locations. |

**Snapshot date:** November 30, 2026. License-expiration calculations and risk windows are measured from this date.

## Methodology

### 1. Data Cleaning and Preparation

The DCWP active food-license dataset was used as the base table.

The preparation process included:

- Standardizing column names, business names, and addresses.
- Removing formatting inconsistencies from street addresses.
- Converting reported square footage into numeric values.
- Extracting latitude and longitude from geographic reference fields.
- Checking and matching records across the four datasets.

Of the 11,159 licensed food stores, 10,932 (98%) had usable geographic coordinates. The remaining 227 stores were excluded from the final one-row-per-store database.

The resulting database contains **10,932 rows and 32 columns**, with missing or unverified information represented through explicit values and flags.

### 2. Identifying Independent Businesses and Chains

Businesses were classified using the frequency of their normalized legal entity or owner names in the food-license dataset:

- **Independent:** One occurrence.
- **Small chain:** 2–5 occurrences.
- **Large chain:** 6 or more occurrences.

This resulted in:

- 10,092 independent stores (90.4%).
- 259 small-chain stores (2.3%).
- 808 large-chain stores (7.2%).

### 3. Defining a Bodega

Since there is no single official database or universal definition of a bodega, the project uses a transparent rule-based classification.

A candidate store must:

- Be classified as independent.
- Have reported square footage of 5,000 sq. ft. or less, or have unknown square footage.
- Have a bodega-style name containing terms such as deli, grocery, bodega, mini mart, market, mercado, or tienda.
- Not contain exclusion terms such as pharmacy, drug, dollar, or warehouse.

Confidence levels:

- **High confidence:** Meets the base criteria and has either a grocery-class liquor-license match or an OpenStreetMap match.
- **Medium confidence:** Meets the name and base criteria but lacks the additional confirmation.
- **Low confidence:** Grocery-class license without a bodega-style name. These stores are not included in the final bodega count.

The final classification identified **5,371 likely bodegas: 1,686 High-confidence and 3,685 Medium-confidence stores.**

### 4. Identifying Cultural Signals in Business Names

Normalized business names were searched for explicit keywords associated with 12 cultural categories:

- Latino
- Arabic / Middle Eastern
- Japanese
- South Asian
- African
- Jewish / Kosher
- Caribbean
- Chinese
- Italian
- Korean
- Eastern European
- Greek

This process identified 616 name-tagged stores across the full database (5.5%), of which 201 were classified as bodegas.

These are name-based signals only. They do not establish the identity of business owners, customers, or surrounding neighbourhood populations.

### 5. Geographic Clustering

The project used **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** to identify nearby bodegas sharing the same name-based cultural category.

The clustering was applied only to culturally tagged bodegas, not to every store in the database.

Parameters:

- Distance threshold (`eps`): 500 metres.
- Minimum number of nearby stores (`min_samples`): 3.
- Clustering was performed separately for each cultural category.

The analysis identified six clusters containing 26 bodegas across four cultural categories:

| Cultural Category | Borough | Stores |
|---|---|---:|
| South Asian | Queens | 7 |
| Latino | Bronx | 6 |
| African | Bronx | 4 |
| Latino | Manhattan | 3 |
| Latino | Queens | 3 |
| Arabic / Middle Eastern | Brooklyn | 3 |

These clusters represent small geographic groupings of businesses with shared name-based signals. They should not be interpreted as maps of entire cultural communities.

### 6. Liquor-License Matching and Risk Classification

NYSLA liquor-license records were matched to food-license stores using business names, addresses, ZIP codes, and geographic proximity.

The matching process used:

- A 50-metre candidate radius.
- Name similarity weighted at 50%.
- Address similarity weighted at 30%.
- ZIP-code agreement weighted at 20%.

Exact and strong matches were retained. A total of 2,670 stores had verified matches:

- 647 exact matches.
- 2,023 strong matches.

Another 547 ambiguous matches were excluded from the verified count.

License risk was classified using the November 30, 2026 snapshot date:

- **High:** License expired or expires within 90 days.
- **Medium:** License expires within 91–180 days.
- **Low:** License expires after more than 180 days.
- **No license data:** No exact or strong verified match.

There were 247 verified high-risk licenses, including 40 expired licenses and 207 expiring within 90 days. Another 150 verified licenses were classified as medium risk.

### 7. Business Pressure Score

A transparent rule-based pressure score was developed to examine the combination of license timing and nearby competition.

The score ranges from 0 to 4:

| Indicator | Points |
|---|---:|
| High liquor-license risk (expired or expiring within 90 days) | +2 |
| Medium liquor-license risk (expiring within 91–180 days) | +1 |
| Dense competition: 12 or more other food stores within 250 metres | +1 |
| A large chain within 300 metres | +1 |

The resulting score is classified as:

- **High pressure:** 3–4 points.
- **Medium pressure:** 2 points.
- **Low pressure:** 0–1 point.

Store type is deliberately excluded from the formula. A business is not assigned additional pressure simply because it is classified as a bodega.

The score is an indicator of observed business pressure, not a prediction of closure.

---

## Data Validation and Methodological Decisions

Several checks were performed to assess the quality of the matching and classification process.

**OpenStreetMap matching:** Stores were matched within 40 metres of an OSM point and required at least 0.70 name similarity. This produced 1,125 matches, of which 815 (72.4%) were flagged as bodegas.

**Restaurant inspection matching:** Although 7,118 food stores had an inspected establishment within 50 metres, applying business-name similarity left only 52 verified matches. Inspection data was therefore excluded from the final database and pressure score.

**Cultural keyword review:** Business-name samples and matching results were reviewed to remove broad terms that produced incorrect cultural classifications. The final keyword rules were intentionally conservative.

**Predictive model removal:** An earlier prediction model was removed because its target variable was constructed from the same inputs used by the model. This produced a misleading perfect score through circular logic, rather than demonstrating genuine predictive accuracy. The final project therefore uses a transparent rule-based pressure indicator instead.

## Results: Pressure Score Distribution

The final database contains the following recorded pressure scores:

| Score | Number of Stores |
|---|---:|
| 0 | 4,732 |
| 1 | 4,427 |
| 2 | 1,637 |
| 3 | 104 |
| 4 | 32 |

These counts must be interpreted alongside the license-data completeness flag.

Only 2,670 of the 10,932 stores have exact or strong verified liquor-license matches. The remaining 8,262 stores lack verified license data. Missing license information does not indicate low risk or safety.

The six cultural clusters also have limited verified license coverage, so cluster-level license-risk percentages should not be generalized.

---

## Limitations and Responsible Interpretation

This project works with administrative records and observable business information. Its findings have several important limitations.

**No confirmed closure outcomes:** The datasets provide a snapshot of active food licenses and liquor-license records. They do not establish which stores have actually closed. The pressure score is therefore not a probability or forecast of closure.

**Business names are not identities:** Cultural categories are inferred only from words in business names. They do not establish cultural ownership, customer identity, or neighbourhood demographics.

**Small geographic clusters:** The six clusters contain only 26 bodegas. They are local groupings, not comprehensive representations of cultural communities.

**Approximate matching:** Business matching depends on selected geographic distances and name/address similarity thresholds. Different thresholds may produce different results.

**Uneven data coverage:** Only 2,670 stores have exact or strong liquor-license matches. OSM produced 1,125 matches, while restaurant inspection data yielded only 52 verified matches.

**Single snapshot:** The results describe November 30, 2026, rather than changes over time.

The analysis is intended to examine aggregate patterns, not make assumptions about individual business owners or customers. Individual business pressure scores should not be presented as claims that a particular store will close.

---

## Tools and Technologies

- **Python:** Data cleaning, processing, matching, and analysis.
- **Pandas and NumPy:** Data manipulation and numerical operations.
- **SciPy:** Geographic proximity and spatial analysis tools.
- **Scikit-learn:** DBSCAN clustering.
- **Matplotlib:** Data visualization.
- **Jupyter Notebook:** Reproducible analysis workflow.
- **HTML, CSS and JavaScript:** Interactive project visualization.

## Future Directions

Further research could:

- Compare historical food-license and liquor-license snapshots to identify businesses that may have disappeared.
- Test whether the pressure indicators distinguish stores that actually closed.
- Validate name-based cultural patterns against Census tract data on language and ancestry.
- Explore more suitable inspection datasets, including relevant New York State Agriculture & Markets records, for better bodega-level coverage.

---

**Bodega Block** is an exploration of how public administrative data can be combined to make neighbourhood business patterns more visible, while remaining transparent about what the data can and cannot tell us.
