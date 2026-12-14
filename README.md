# WNP
Water quality, stable isotopes, and sedimentary Chironomid (Diptera) remains from 37 ponds in Wapusk National Park, Manitoba
————————————————————————

Water quality, stable isotopes, and sedimentary Chironomid (Diptera) remains from 37 ponds in Wapusk National Park, Manitoba

Isaac Armstrong1, Andrew S. Medeiros1*, Frédéric Bouchard2, Lauren MacDonald3, Roland Hall4, and Brent B. Wolfe3.

1. Department of Earth and Environmental Science, Dalhousie University, Canada
2. Department of Applied Geomatics, Université de Sherbrooke, Sherbrooke, Canada
3. Department of Geography and Environmental Studies, Wilfrid Laurier University, Waterloo, Canada
4. Department of Biology, University of Waterloo, Waterloo, Canada

*Corresponding author: Andrew.medeiros@dal.ca 

This dataset presents water chemistry, water stable isotopes, sediment geochemistry, and chironomid head capsule remains for 37 ponds from Wapusk National Park, Manitoba. It also contains the scripts to replicate the analyses and produce basic versions of the plots in the companion paper which has been submitted for publication in Limnologica.  

————————————————————————

Methods

Water samples for chemistry and isotope composition were collected from 37 shallow ponds within WNP three times per year from 2010 to 2012: in June (after ice melt), July (peak summer heat), and September (before ice-on). Note that two ponds, WAP 10 and WAP 11, had multiple desiccation events during sampling (prohibiting yearly averaging of data), and were not included in statistical analyses. On each visit, a YSI 600QS meter was used to measure pH, conductivity, dissolved oxygen, and water temperature at each pond. For water chemistry, samples were collected in bottles positioned ~10 cm below the surface. Filtering of water samples for analyses prior to laboratory transport occurred at the Churchill Northern Studies Centre. Surface area for each pond was measured using the measure tool in QGIS v. 3.34.1 (https://QGIS.org) on the Carto Voyager basemap layer projected in EPSG: 4326.

For DIC and DOC, samples were filtered (0.45-µm cellulose acetate filter) within 12 h of sample collection, then measured at Environment Canada’s National Laboratory for Environmental Testing in Burlington Ontario. Subsequent water chemistry analyses were conducted at the University of Waterloo. Chlorophyll-a (chl-a) concentrations were measured at the University of Waterloo Aquatic Ecology Group Analytical Laboratory by filtering water through 0.7 µm filters then measured with standard fluorometric techniques (Parson and Strickland, 1963). Ion and nutrient analyses were conducted at the Biogeochemistry Lab at the University of Waterloo. Ion chromatography (DIONEX ICS 3000, IonPac AS18 and CS17 analytical columns) was used to measure concentrations of major ions (Cl-, SO42-, Na+, K+, Mg2+, Ca2+). Colorimetric techniques (Bran Luebbe AA3, Seal Analytical, Seattle, U.S.A) were used to determine concentrations of total phosphorus (TP, Method G-188-097), nitrate and nitrite (NO3- + NO2-, Method G-109-94), ammonium (NH4+, Method G-102-93), and total Kjeldahl nitrogen (TKN, Method G-189-097). Water samples for oxygen and hydrogen isotope composition were collected in 30-mL HDPE bottles and were measured using continuous flow isotope mass spectrometry at the University of Waterloo Environmental Isotope Laboratory Results are expressed in δ-values, representing deviations in per mil (‰) from the Vienna Standard Mean Ocean Water, with δ18O normalized to -55.5‰ and δ2H normalized to -428‰ for Standard Light Antarctic Precipitation (Coplen, 1996) To characterize the influence of evaporation, we calculated deuterium excess (d-excess = δ2H – 8 δ18O; Dansgaard 1964) as a measure of offset from the GMWL, which has a d-excess of 10 ‰. 

Surface-sediment samples were collected from the 37 study ponds in WNP in 2012 using a coring tube (38 mm internal diameter) and the uppermost 1-2 cm of sediment was transferred into sterile Whirl-Pak backs and stored in the dark at 4ºC until analysis. Subsamples of sediment were processed for loss on sequential heating. Approximately 0.3 g of wet sediment was used to determine water content (weight loss on heating, 90°C for 24 hours), organic matter (loss on ignition, 550°C for 1 hour) and carbonate content (loss on combustion, 950°C for 1 hour) following standard methods (Heiri et al., 2001). The residue after loss on combustion was also used to determine mineral matter content. 

For geochemical analysis, subsamples were prepared by treating with 10% HCl to remove carbonates and subsequently rinsed with de-ionized water until a neutral pH was achieved following standard methods (Wolfe et al., 2001). Samples were then freeze-dried and sieved (500 µm) and the fine fraction was analyzed for elemental and isotopic composition of C and N at the University of Waterloo Environmental Isotope Laboratory. Stable C isotope ratios are reported relative to the Vienna-Pee-dee Belemnite (VPDB) standard, while stable N isotopes are reported relative to atmospheric nitrogen (AIR). Subsamples of sediment were processed from each pond for chironomid analyses following Walker (2001). Approximately 1-4 g wet sediment from the top 1-2 cm was washed through nested 212 µm and 106 µm sieves with de-ionized water. Samples were sifted to extract chironomids with the aid of a stereomicroscope. Sifted specimens were mounted onto glass slides with Entellan® mounting medium and identified at 400-100x magnification.

Environmental variables collected and associated units, see excel file “/Variable Metadata.xlsx” for more information:

δ2H (‰) 
δ18O (‰) 
Ca2+ (mg/L) 
Chl-a (µg/L) 
Conductivity (µS/cm) 
d-excess (‰) 
Dissolved inorganic carbon (DIC) (mg/L) 
Dissolved oxygen (DO)  (mg/L) 
Dissolved organic carbon (DOC) (mg/L) 
K+ (mg/L) 
pH 
Phaeophytin (µg/L) 
Sediment δ13C (‰VPDB) 
Sediment δ15N (‰AIR) 
Sediment carbonate content (%) 
Sediment C:N 
Sediment organic content (%) 
SO42- (mg/L) 
Surface area (ha)
Surface water temperature (ºC) 
Total Kjeldahl Nitrogen (TKN) (µg/L) 
Total Phosphorus (TP) (µg/L) 

————————————————————————


Datafiles [11]

Data files include raw data and data which has been formatted/collated for use in specific analyses, designed to be called by the included R notebook file which includes lines of code to subset the correct columns (by #).

/Variable_Metadata.xlsx

A table of information for environmental variables, names, units, and statistical transformations.

/Seasonal_water_chem.xlsx

Contains information on water chemistry and isotopes for the 35 WNP ponds analyzed by the study sorted by month and ecozone code (ecocode). 
Values for each month are averaged across sampling years
Sheets: [1] transformed (ln-transformed data), [2] untransformed (raw data), [3] September subset for the CF sites, and [4] explanation of variables and units. 

/w_c.csv

This contains chironomid count data for the 22 ponds where chironomids were present for relative abundance to be quantified. WAP10 and WAP11 are included here though they were not included in subsequent analyses.

/w_c_rel_ab.csv

This contains chironomid relative abundance (%) data for the 19 ponds where chironomid assemblages were analyzed. 

/w_env.csv

This is environmental data (lat/longs, water chemistry, sediment geochemistry, d-excess, and chironomid presence/absence) for the 35 WNP sites analyzed by the study. The environmental data are transformed to assume normality; most water chemistry data were ln-transformed, d-excess and pH were not transformed, and sediment geochemistry was either ln- or sqrt-transformed. Water chemistry and d-excess data presented are averages of September, June, and July data from 2010-2012.

/w_env_all.csv

This is the environmental data for all WNP sites for each month (in wide format)

/w_env_sept.csv
/w_env_june.csv 
/w_env_july.csv

This is environmental data (lat/longs, water chemistry, d-excess, and chironomid presence/absence) for the 35 WNP sites analyzed by the study, separated into each month (averaging water chemistry/d-excess values from 2010 to 2012). The environmental data are transformed to assume normality; most water chemistry data were ln-transformed while d-excess and pH were not transformed.

/w_env_gradient.csv

This file contains the subset of environmental information used to construct the summary variable representing the ecotonal gradient in WNP. 

/wnp_rda_all.csv

This file contains the collated environmental data (geochemistry, June/July/September water chemistry) used in the forward-selection RDA process.

————————————————————————

Scripts [1]

All scripts have been collated into an annotated R Notebook (.Rmd) file, which includes calls for the necessary packages. 

/WNP Analyses.Rmd 

Within this script the analyses are separated into chunks. However, chunks are not self-contained and need to be run in order:

[1] Library chunk with all packages to be loaded or for user to install with install.packages(), and function creation for 
fun.stars which is needed to visualize the STARS results on the riojaPlot

[2] Binomial GLMs for chironomid presence/absence with code to test different environmental variables and visualize results; uses files "w_env.csv", "w_env_sept.csv", "w_env_june.csv", and "w_env_july.csv" 

[3] Construction of the ecotonal gradient (summary variable representing WNP ecotone, made from Moran eigenvector mapping [MEM] of pond data (water chem, sediment geochemistry, stable isotopes) summarized with Principal Component Analysis. It also analyses chironomid assemblages over the gradient with PCA, STARs, and Mann-Kendall. Uses files "w_env_gradient.csv" and "w_c.csv"

[4] The riojaplot script to visualize how chironomid assemblages change over the gradient. Also recreates plots from the graphical abstract. Uses the file "wnp_c_rel_ab.csv"

[5] Script to produce the boxplots of water chemistry / d-excess from coastal fen and non-coastal fen ponds, showing spatial and seasonal variability. Uses the file "Seasonal_water_chem.xlsx" and sheet "Untransformed"

[5] Chironomid RDA, forward-stepped, with all environmental and sediment geochemistry variables. Also passively plots significant environmental predictors, and the aquatic ecotone MEM, onto the chironomid PCA using envfit. Uses the files "w_c.csv" and "wnp_rda_all.csv"

[6] This plots the CF sites by September TKN values in riojaPlot. Uses the file "wnp_c_rel_ab.csv"

————————————————————————

References 

Coplen, T.B. (1996) New guidelines for reporting stable hydrogen, carbon, and oxygen isotope-ratio data. Geochimica et Cosmochimica Acta, 60, 3350-3360.

Dansgaard, W. (1964) Stable isotopes in precipitation. Tellus, 16, 436-468. 

Heiri, O., Lotter, A.F. & Lemcke, G. (2001) Loss on ignition as a method for estimating organic and carbonate content in sediments: reproducibility and comparability of results. Journal of Paleolimnology, 25, 101-110.

Parsons, T.R., and Strickland, J.D.H. (1963) Discussion of spectrophotometric determination of marine-plant pigments with revised equations for ascertaining chlorophylls and carotenoids. Journal of Marine Research, 21, 155-163.

Walker, I.R. (2001) Midges: Chironomidae and related Diptera. In: Smol, J.P., Birks, H.J.B., & Last, W.M. (Eds.) Tracking Environmental Change Using Lake Sediments, Volume 4: Zoological Indicators. Springer, Dordrecht, pp. 43-66. 

Wolfe, B.B., Edwards, T.W.D., Elgood, R.J., Beuing, K.R.M. (2001) Carbon and oxygen isotope analysis of lake sediment cellulose: methods and applications. Pp. 373-400 in W. M. Last and J.P. Smol, eds. Tracking environmental change using lake sediments: physical and chemical techniques, developments in paleoenvironmental research Vol 2. Kluwer Academic Publishers, Dordrecht. 
