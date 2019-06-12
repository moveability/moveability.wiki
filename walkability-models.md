# Portland, USA

Lots of useful refs from [portland](https://trec.pdx.edu/news/context-specific-modeling-supports-strategic-multimodal-investments), including

- [Better Representation of the Pedestrian Environment in Travel Demand Models (2013)](https://nitc.trec.pdx.edu/research/project/510)
- [Development of a Pedestrian Demand Estimation Tool (2015)](https://trec.pdx.edu/research/project/677)
- [Transferability & Forecasting of the Pedestrian Index Environment (PIE) for Modeling Applications (2019)](https://trec.pdx.edu/research/project/1028)

### Better Representation of the Pedestrian Environment in Travel Demand Models (2013)

This presents the original development of a "Pedestrian Index of the Environment (PIE)", itself built of 6 factors, each aggregated into 264-foot square "Pedestrian Analysis Zones (PAZs)". The PIE extends from a specific Portland model which quantified the following components, each on a 1-5 scale:

1. Bicycle Access (as density of links within 1 mile radius);
2. Block Size (a metric of "diversity" that is inversely proportional to avg size);
3. Access to Parks (street network distance to nearest);
4. People per Acre;
5. Sidewalk Density (quarter mile radius);
6. Transit Access (sum of peak-hour service frequencies per hour over area within 1/4 mile radius); and
7. Urban Living Infrastructure (inventory of nearby "points of interest").

Portland initially summed these 7 variables; the PIE threw them into a linear regression against observed behaviour from the Oregon Household Activity Survey (2011). Access to Parks had the weakest relationship and was accordingly removed from the tool; the remaining factors had the following weightings, standardized to percentages so expected values are 16.67:

| factor | weighting |
| --- | --- |
| Bicycle Access | 14.04 |
| Block Size | 15.43 |
| People per Acre | 23.07 |
| Sidewalk Density | 14.21 |
| Transit Access | 17.65 |
| Urban Living Infrastructure | 15.60 |

They then used this PIE in conjunction with household-based socio-econonic variables to simulate trip generation, with a sample of the data (10%) held for validation. The model simply aimed to estimate the modal share of walking trips, which it did very well.
The 2013 report includes a very comprehensive literature review.

### Development of a Pedestrian Demand Estimation Tool (2015)

This "model development is guided by the following points" - themselves extended from the 2013 study, and directly quoted here:

1. *Distance sensitivity*: Pedestrians are highly responsive to distance, so choice sets are
constrained to local destinations based upon some threshold. Distance sensitivity likely
varies by trip purpose.
2. *Pedestrian supports*: Some built environment influences are unique to pedestrian travel,
particularly when measured at a fine spatial scale around origins, destinations and along
the potential route. Existing destination choice studies test pedestrian environment
variables that are coarse in either definition (Eash, 1999) or geographic scale (Khan et al.,
2014), leaving room for improvement. For example, this study incorporates the
pedestrian index of the environment (PIE), a detailed and fine-grained measure developed
previously by the authors (Clifton et al., 2013).
3. *Pedestrian barriers*: Barriers or deterrents to walking such as steep slopes, higher traffic
speeds and volumes, parking characteristics, and industrial-type employment may affect
the choice of destination.
4. *Socioeconomic characteristics*: Traveler characteristics like income or age may moderate
some of these effects.

The model itself is a standard multinomial logit model which sums the following log-transformed components:

1. Impedance (shortest network distance between centroids);
2. Size/attractiveness - a sum of various size variables including employment in various categories, and number of households;
3. Pedestrian Support - the PIE;
4. Pedestrian Barriers - including mean slope in destination area; presence of freeways; and proportional or industrial-type employment;
5. Travel characteristics - to account for demographic dependence.

Results were segmented by six trip purposes: Home-based Work (HBW), shopping (HBS), recreation (HBR), and other (HBO); and non-home-based work (NHBW) and non-work (NHBNW). Distance alone had the greatest effect in all cases. For HBW, HBS, HBR, distance interacted significantly with demographic factors (having children; car ownership). Job density also strongly correlated with work-based trip probabilities. PIE had less impact, but still had the most for the NHB variables, and was insignificant only for HBW and HBR, although nearby parks increased HBR rates by 58%. Pedestrian barriers were all significant, with effects as expected. Concluding statement (at end of "Model Estimation"; p14)

> Increasing a destination’s PIE score by 10 points was equivalent to increasing the number of
jobs/households there by 52–85%.

### Transferability & Forecasting of the Pedestrian Index Environment (PIE) for Modeling Applications (2019)

Aims to "provide several guidelines for the construct of walkability indices, including
variables and spatial scales," notably through extending previous research to a comparison between 6 different cities. Mostly updates the PIE to a new PIE_{bg}, which is PIE applied at the **coarser** "Census block geographic unit" level.

They use the US EPA's ["Smart Location Database"](https://www.epa.gov/smartgrowth/smart-location-mapping#SLD), from which they extract the following variables:

1. People per acre;
2. Urban Living Infrastructure - density of commercial and entertainment employment (and only these);
3. Transit Accessibility - aggregate frequency of all transit at peak hour; and
4. Total road network density - miles per square mile.

They only really end up comparing Portland with Los Angeles, and conclude that the PIE_{bg} is transferrable between locations, and that it is a good predictor of model share of walking trips.