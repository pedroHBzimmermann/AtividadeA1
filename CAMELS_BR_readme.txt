
################################################################

(1) Description

This is the CAMELS-BR dataset (Catchment Attributes and MEteorology for Large-sample Studies - Brazil) accompanying the paper:
Chagas, V. B. P., Chaffe, P. L. B., Addor, N., Fan, F. M., Fleischmann, A. S., Paiva, R. C. D., and Siqueira, V. A.: CAMELS-BR: hydrometeorological time series and landscape attributes for 897 catchments in Brazil, Earth Syst. Sci. Data, 12, 2075-2096, https://doi.org/10.5194/essd-12-2075-2020, 2020.

CAMELS-BR provides daily observed streamflow time series for 4,025 stream gauges, daily observed rainfall for 11,853 rain gauges, daily meteorological time series and 65 attributes for 897 catchments in Brazil.

The daily hydrometeorological time series include (i) observed streamflow accompanied by quality control information, (ii) precipitation extracted from five products, (iii) actual evapotranspiration extracted from three products, (iv) potential evapotranspiration extracted from two products, (v) reference evapotranspiration extracted from one product, (vi) minimum, mean, and maximum temperature extracted from three products, and (vii) soil moisture extracted from two products.

The 65 catchment attributes cover properties such as (i) topography, (ii) climate, (iii) hydrology, (iv) land cover, (v) geology, (vi) soil, and (vii) human intervention.

The data follow the same standards as other CAMELS datasets such as for the United States (https://doi.org/10.5194/hess-21-5293-2017), Chile (https://doi.org/10.5194/hess-22-5817-2018), and Great Britain (https://doi.org/10.5194/essd-2020-49).

How to cite: Chagas, V. B. P., Chaffe, P. L. B., Addor, N., Fan, F. M., Fleischmann, A. S., Paiva, R. C. D., and Siqueira, V. A.: CAMELS-BR: hydrometeorological time series and landscape attributes for 897 catchments in Brazil, Earth Syst. Sci. Data, 12, 2075-2096, https://doi.org/10.5194/essd-12-2075-2020, 2020.


################################################################

Readme file created by Vinicius B. P. Chagas, March 2025 (vbchagas@gmail.com).


################################################################

(2) Changelog

Changes in CAMELS-BR version 1.2:

Major changes:

- Updated streamflow time series up to February 2025 (where available), as obtained from ANA's website on 27 February 2025 (ANA - Brazilian National Water and Sanitation Agency - http://www.snirh.gov.br/hidroweb/). Some historical records have changed slightly due to ANA's quality control procedures. For eight gauges (gauge IDs: 13880000, 39185000, 46830000, 64843000, 75550000, 75780000, 81683000, 87317060), data are merged from 2025 and 2019 records (i.e. from CAMELS-BR version 1.1).
- Increased the stream gauge coverage to 4025 stream gauges (including both quality-controlled and non-quality-controlled series), up from 3679 in version 1.1.
- Added daily observed rainfall time series for 11853 rain gauges (not catchment averages), as obtained from ANA's website on 27 February 2025 (ANA - Brazilian National Water and Sanitation Agency - http://www.snirh.gov.br/hidroweb/). Data include quality flags but are mostly not quality-controlled.
- Added a GeoPackage file with coordinates for 11853 rain gauges.
- Updated precipitation time series (catchment averages) up to October 2024 (where available). Now derived from: CHIRPS v2.0; CPC; ERA5-Land; MSWEP v2.8; and BR-DWGD v3.2.3 (when at least 95% of the catchment area lies within Brazil - 864 catchments).
- Updated actual evapotranspiration time series (catchment averages) up to October 2024 (where available). Now derived from: GLEAM v4.2a; ERA5-Land; and MGB-SA.
- Updated potential evapotranspiration time series (catchment averages) up to October 2024 (where available). Now derived from GLEAM v4.2a and ERA5-Land.
- Added reference evapotranspiration time series (catchment averages). Derived from BR-DWGD v3.2.3 (when at least 95% of the catchment area lies within Brazil).
- Updated daily maximum, mean, and minimum temperature time series (catchment averages) up to October 2024 (where available). Now derived from: CPC; ERA5-Land; and BR-DWGD v3.2.3 (when at least 95% of the catchment area lies within Brazil).
- Added daily soil moisture time series (catchment averages) up to December 2024 (where available). Computed from GLEAM v4.2a and ERA5-Land.
- Improved meteorological data processing. Catchment averages now account for pixel fraction coverage.
- Reformatted meteorological time series files. Files now includes data from different products, with columns renamed for clarity.
- Hydrological and climatic indices were not updated, despite the new streamflow and meteorological data.

Minor changes:

- Updated stream gauge coordinates based on ANA's website on 27 February 2025. Coordinates were updated for 73 gauges in the 897 selected catchments and for 298 gauges across all catchments.
- Streamflow time series now include quality flag values from 0 to 7, previously from 0 to 4 in CAMELS-BR version 1.1. Flags from 5 to 7 may be present only in the last few years of data.
- Streamflow time series files for the 897 selected gauges now include values in both millimeters per day and cubic meters per second.
- Removed streamflow time series with fewer than 180 days of measurement.
- Converted gauge and catchment spatial data from Shapefile (.shp) to GeoPackage (.gpkg).
- Catchment areas computed by GSIM (in files "camels_br_location.txt" and "location_gauges_streamflow.gpkg") flagged as "caution" for quality were set to "nan" due to low reliability.
- Updated catchment areas computed by ANA (in files "camels_br_location.txt" and "location_gauges_streamflow.gpkg") to reflect the newest ANA's data from 27 February 2025. Streamflow values in millimeters per day remain unchanged because unit conversions rely on GSIM areas.
- Set catchment areas with zero squared kilometers, as computed by ANA, to "nan".
- Removed CPC daily mean temperature time series (catchment averages) because they were a simple average of minimum and maximum temperatures. For daily mean temperatures, refer to ERA5-Land data (now included) as they are computed from hourly data.

Changes in CAMELS-BR version 1.1:

- Added two climatic indices: et_mean and asynchronicity.
- Added simulated streamflow time series (from 1980 to 2014) for 593 catchments using the continental-scale MGB-SA model (Siqueira et al., 2018). Only gauges with upstream area difference < 10 % were included in the dataset.  
- Removed the streamflow time series of 34 gauges located outside Brazil, reducing from 3713 to 3679 gauges with available data.
- Added the areas of the 3679 catchments according to ANA (the Brazilian National Water Agency) and GSIM (Global Streamflow Indices and Metadata Archive; Do et al., 2018) to the location attributes (camels_br_location.txt).
- Added a shapefile with the location of the 3679 gauges and their respective catchment areas according to ANA and GSIM.
- Some attributes that referred to fractions (ranging from 0-1) now refer to percentages.
- Changed the name of some attributes to increase consistency in the dataset.
- Fixed incorrect gauge_id values in the catchment boundaries shapefile.


################################################################

(3) Data set contents


################################################################

(3.1) "01_CAMELS_BR_attributes"

This directory contains 9 text files with the catchment attributes according to their categories and 1 Excel file with the description of the attributes and their associated units.
Missing values are represented by "nan".


################################################################

(3.2) "02_CAMELS_BR_streamflow_all_catchments"

This directory contains 4025 files with daily streamflow time series, as obtained from ANA's website on 27 February 2025 (Brazilian National Water and Sanitation Agency - http://www.snirh.gov.br/hidroweb/). Considerable portions of the data have not been quality controlled.
For eight gauges (gauge ID 13880000, 39185000, 46830000, 64843000, 75550000, 75780000, 81683000, 87317060), the data is computed by merging those obtained on the 27 February 2025 with those obtained in 2019 (i.e. from CAMELS-BR version 1.1).
Each file refers to the time series of a stream gauge. The gauge ID is the first eight digits of the file name. Missing values are represented by "nan".

Column "streamflow_m3s" 	- daily observed streamflow in cubic meters per second.
Column "qual_control_by_ana" 	- is set to 1 if the data was quality checked by ANA (Brazilian National Water and Sanitation Agency) and a value of 0 otherwise.
Column "qual_flag" 		- reliability of streamflow estimates. It is provided by ANA and consists of the following quality flags: 0, when there is no description; 1, streamflow resulted from stream stage measurements and the rating-curve; 2, streamflow estimated by ANA, i.e., without stream stage measurements; 3, streamflow values marked as doubtful; 4, stream water level below the range of the stream stage; 5, the river cross section has changed; 6, dry river bed; 7, stream water level above the range of the stream stage. Please note that quality flags from 5 to 7 may only be present in the last few years of data.


################################################################

(3.3) "03_CAMELS_BR_streamflow_selected_catchments"

This directory contains 897 files with daily streamflow time series of selected catchments, as obtained from ANA's website on 27 February 2025 (Brazilian National Water and Sanitation Agency - http://www.snirh.gov.br/hidroweb/).
For eight gauges (gauge ID 13880000, 39185000, 46830000, 64843000, 75550000, 75780000, 81683000, 87317060), the data is computed by merging those obtained on the 27 February 2025 with those obtained in 2019 (i.e. from CAMELS-BR version 1.1).
Each file refers to the time series of a stream gauge. The gauge ID is the first eight digits of the file name. Missing values are represented by "nan".

Column "streamflow_m3s" 	- daily observed streamflow in cubic meters per second.
Column "streamflow_mm" 		- daily observed streamflow in millimeters per day.
Column "qual_control_by_ana" 	- is set to 1 if the data was quality checked by ANA (Brazilian National Water and Sanitation Agency) and a value of 0 otherwise.
Column "qual_flag" 		- reliability of streamflow estimates. It is provided by ANA and consists of the following quality flags: 0, when there is no description; 1, streamflow resulted from stream stage measurements and the rating-curve; 2, streamflow estimated by ANA, i.e., without stream stage measurements; 3, streamflow values marked as doubtful; 4, stream water level below the range of the stream stage; 5, the river cross section has changed; 6, dry river bed; 7, stream water level above the range of the stream stage. Please note that quality flags from 5 to 7 may only be present in the last few years of data.


################################################################

(3.4) "04_CAMELS_BR_streamflow_simulated"

This directory contains 593 files with simulated daily streamflow time series of selected catchments using the large-scale MGB-SA model (Modelo de Grandes Bacias; Siqueira et al., 2018).
Each file refers to the time series of a stream gauge. The gauge ID is the first eight digits of the file name. Missing values are represented by "nan".

Column "simulated_streamflow_m3s" 	- daily simulated streamflow in cubic meters per second.


################################################################

(3.5) "05_CAMELS_BR_precipitation"

This directory contains 897 files with daily precipitation time series (catchment averages) extracted from:

- BR-DWGD v3.2.3 (Xavier et al., 2022), only available for catchments with at least 95% of its area within Brazil's boundaries - 864 catchments;
- CHIRPS v2.0 (Funk et al., 2015);
- CPC (NOAA, 2024b);
- ERA5-Land (Munoz-Sabater et al., 2021);
- MSWEP v2.8 (Beck et al., 2019).

Each file refers to the time series of a selected catchment. The gauge ID of the catchment is the first eight digits of the file name. Missing values are represented by "nan".

Column "p_brdwgd" 	- catchment averages of precipitation in millimeters per day as extracted from BR-DWGD v3.2.3.
Column "p_chirps"	- catchment averages of precipitation in millimeters per day as extracted from CHIRPS v2.0.
Column "p_cpc" 		- catchment averages of precipitation in millimeters per day as extracted from CPC.
Column "p_era5land" 	- catchment averages of precipitation in millimeters per day as extracted from ERA5-Land.
Column "p_mswep" 	- catchment averages of precipitation in millimeters per day as extracted from MSWEP v2.8.


################################################################

(3.6) "06_CAMELS_BR_actual_evapotransp"

This directory contains 897 files with daily actual evapotranspiration time series (catchment averages) extracted from:

- GLEAM v4.2a (Miralles et al., 2011; Miralles et al., 2025);
- ERA5-Land (Munoz-Sabater et al., 2021);
- MGB-SA (Siqueira et al., 2018).

Each file refers to the time series of a selected catchment. The gauge ID of the catchment is the first eight digits of the file name. Missing values are represented by "nan".

Column "aet_gleam" 	- catchment averages of actual evapotranspiration in millimeters per day as extracted from GLEAM v4.2a.
Column "aet_era5land" 	- catchment averages of actual evapotranspiration in millimeters per day as extracted from ERA5-Land.
Column "aet_mgb" 	- catchment averages of actual evapotranspiration in millimeters per day as extracted from MGB-SA.


################################################################

(3.7) "07_CAMELS_BR_potential_evapotransp"

This directory contains 897 files with daily potential evapotranspiration time series (catchment averages) extracted from:

- GLEAM v4.2a (Miralles et al., 2011; Miralles et al., 2025);
- ERA5-Land (Munoz-Sabater et al., 2021);

Each file refers to the time series of a selected catchment. The gauge ID of the catchment is the first eight digits of the file name. Missing values are represented by "nan".

Column "pet_gleam" 	- catchment averages of potential evapotranspiration in millimeters per day as extracted from GLEAM v4.2a.
Column "pet_era5land" 	- catchment averages of potential evapotranspiration in millimeters per day as extracted from ERA5-Land.


################################################################

(3.8) "08_CAMELS_BR_reference_evapotransp"

This directory contains 864 files with daily reference evapotranspiration time series (catchment averages) extracted from:

- BR-DWGD v3.2.3 (Xavier et al., 2022), only available for catchments with at least 95% of its area within Brazil's boundaries - 864 catchments.

Each file refers to the time series of a selected catchment. The gauge ID of the catchment is the first eight digits of the file name. Missing values are represented by "nan".

Column "eto_brdwgd" 	- catchment averages of reference evapotranspiration in millimeters per day as extracted from BR-DWGD v3.2.3.


################################################################

(3.9) "09_CAMELS_BR_temperature"

This directory contains 897 files with daily minimum, mean, and maximum temperature time series (catchment averages) extracted from:

- CPC (NOAA, 2024a);
- ERA5-Land (Munoz-Sabater et al., 2021);
- BR-DWGD v3.2.3 (Xavier et al., 2022), only available for catchments with at least 95% of its area within Brazil's boundaries - 864 catchments.

Each file refers to the time series of a selected catchment. The gauge ID of the catchment is the first eight digits of the file name. Missing values are represented by "nan".

Column "tmax_cpc" 	- catchment averages of maximum daily temperature in degree Celsius as extracted from CPC.
Column "tmax_era5land" 	- catchment averages of maximum daily temperature in degree Celsius as extracted from ERA5-Land.
Column "tmax_brdwgd" 	- catchment averages of maximum daily temperature in degree Celsius as extracted from BR-DWGD v3.2.3.
Column "tmean_era5land" - catchment averages of mean daily temperature in degree Celsius as extracted from ERA5-Land (based on hourly data).
Column "tmin_cpc" 	- catchment averages of minimum daily temperature in degree Celsius as extracted from CPC.
Column "tmin_era5land" 	- catchment averages of minimum daily temperature in degree Celsius as extracted from ERA5-Land.
Column "tmin_brdwgd" 	- catchment averages of minimum daily temperature in degree Celsius as extracted from BR-DWGD v3.2.3.


################################################################

(3.10) "10_CAMELS_BR_soil_moisture"

This directory contains 897 files with daily soil moisture time series (catchment averages) extracted from:

- GLEAM v4.2a (Miralles et al., 2011; Miralles et al., 2025);
- ERA5-Land (Munoz-Sabater et al., 2021);

Column "sm_surface_gleam"	- catchment averages of surface soil moiture in m3/m3 (cubic meters per cubic meter) as extracted from GLEAM v4.2a.
Column "sm_rootzone_gleam"	- catchment averages of root zone soil moiture in m3/m3 as extracted from GLEAM v4.2a.
Column "sm_layer1_era5land"	- catchment averages of mean daily volumetric soil water in the 1st soil layer (0-7 cm depth) in m3/m3 as extracted from ERA5-Land (based on hourly data).
Column "sm_layer2_era5land"	- catchment averages of mean daily volumetric soil water in the 2nd soil layer (7-28 cm depth) in m3/m3 as extracted from ERA5-Land (based on hourly data).
Column "sm_layer3_era5land"	- catchment averages of mean daily volumetric soil water in the 3rd soil layer (28-100 cm depth) in m3/m3 as extracted from ERA5-Land (based on hourly data).
Column "sm_layer4_era5land"	- catchment averages of mean daily volumetric soil water in the 4th soil layer (100-289 cm depth) in m3/m3 as extracted from ERA5-Land (based on hourly data).


################################################################

(3.11) "11_CAMELS_BR_precipitation_ana_gauges"

This directory contains 11853 files with daily rainfall time series of individual rain gauges. The data was obtained from ANA's website on 27 February 2025 (Brazilian National Water and Sanitation Agency - http://www.snirh.gov.br/hidroweb/). Considerable portions of the data have not been quality controlled.

Each file refers to the time series of a rain gauge. The rain gauge ID is the first five to seven digits of the file name and is not associated with the stream gauge ID. Missing values are represented by "nan".

Column "p_ana_gauge" 		- daily observed rainfall in millimeters per day.
Column "qual_control_by_ana" 	- is set to 1 if the data was quality checked by ANA (Brazilian National Water and Sanitation Agency) and a value of 0 otherwise.
Column "qual_flag" 		- reliability of rainfall measurements. It is provided by ANA and consists of the following quality flags: 0, when there is no description; 1, measurements directly from the rain gauge; 2, rainfall estimated by ANA, i.e., without direct rain gauge measurements; 3, rainfall values marked as doubtful; 4, cumulative rainfall convering the previous days with missing data (i.e., the previous "nan" values).


################################################################

(3.12) "12_CAMELS_BR_catchment_boundaries"

This directory contains 1 GeoPackage file with 897 selected catchment boundaries used in CAMELS-BR to compute the meteorological time series and catchment attributes.
The catchment boundaries were computed by Do et al. (2018) and Gudmundsson et al. (2018).


################################################################

(3.13) "13_CAMELS_BR_gauge_location"

This directory contains 2 GeoPackage files with the location of the 4025 stream gauges with available streamflow time series and 11853 rain gauges with available rainfall time series.
File contents include gauge ID, latitude, longitude, catchment areas according to ANA (Brazilian National Water and Sanitation Agency) and GSIM (Global Streamflow Indices and Metadata Archive; Do et al., 2018), and the confidence of the GSIM catchment area estimates.


################################################################

(4) References

Beck, H. E., Wood, E. F., Pan, M., Fisher, C. K., Miralles, D. G., van Dijk, A. I. J. M., McVicar, T. R. and Adler, R. F.: MSWEP V2 Global 3-Hourly 0.1° Precipitation: Methodology and Quantitative Assessment, Bull. Amer. Meteor. Soc., 100(3), 473-500, doi:10.1175/BAMS-D-17-0138.1, 2019.

Do, H. X., Gudmundsson, L., Leonard, M. and Westra, S.: The Global Streamflow Indices and Metadata Archive (GSIM) - Part 1: The production of a daily streamflow archive and metadata, Earth Syst. Sci. Data, 10(2), 765-785, doi:10.5194/essd-10-765-2018, 2018.

Funk, C., Peterson, P., Landsfeld, M., Pedreros, D., Verdin, J., Shukla, S., Husak, G., Rowland, J., Harrison, L., Hoell, A. and Michaelsen, J.: The climate hazards infrared precipitation with stations - a new environmental record for monitoring extremes, Sci Data, 2(1), doi:10.1038/sdata.2015.66, 2015.

Gudmundsson, L., Do, H. X., Leonard, M. and Westra, S.: The Global Streamflow Indices and Metadata Archive (GSIM) - Part 2: Quality control, time-series indices and homogeneity assessment, Earth Syst. Sci. Data, 10(2), 787-804, doi:10.5194/essd-10-787-2018, 2018.

Miralles, D. G., Holmes, T. R. H., De Jeu, R. A. M., Gash, J. H., Meesters, A. G. C. A. and Dolman, A. J.: Global land-surface evaporation estimated from satellite-based observations, Hydrol. Earth Syst. Sci., 15(2), 453-469, doi:10.5194/hess-15-453-2011, 2011.

Miralles, D. G., Bonte, O., Koppa, A., Baez-Villanueva, O. M., Tronquo, E., Zhong, F., Beck, H. E., Hulsman, P., Dorigo, W., Verhoest, N. E. C., and Haghdoost, S.: GLEAM4: global land evaporation and soil moisture dataset at 0.1 resolution from 1980 to near present, Sci Data, 12, 416, https://doi.org/10.1038/s41597-025-04610-y, 2025.

Munoz-Sabater, J., Dutra, E., Agusti-Panareda, A., Albergel, C., Arduini, G., Balsamo, G., Boussetta, S., Choulga, M., Harrigan, S., Hersbach, H., Martens, B., Miralles, D. G., Piles, M., Rodriguez-Fernandez, N. J., Zsoter, E., Buontempo, C., and Thepaut, J.-N.: ERA5-Land: a state-of-the-art global reanalysis dataset for land applications, Earth System Science Data, 13, 4349-4383, https://doi.org/10.5194/essd-13-4349-2021, 2021.

NOAA: CPC Global Temperature, available from: https://www.psl.noaa.gov/data/gridded/data.cpc.globaltemp.html (Accessed 25 November 2024), 2024a.

NOAA: CPC Global Unified Precipitation, available from: https://climatedataguide.ucar.edu/climate-data/cpc-unified-gauge-based-analysis-global-daily-precipitation (Accessed 25 November 2024), 2024b.

Siqueira, V. A., Paiva, R. C. D., Fleischmann, A. S., Fan, F. M., Ruhoff, A. L., Pontes, P. R. M., Paris, A., Calmant, S. and Collischonn, W.: Toward continental hydrologic-hydrodynamic modeling in South America, Hydrol. Earth Syst. Sci., 22(9), 4815-4842, doi:10.5194/hess-22-4815-2018, 2018.

Xavier, A. C., Scanlon, B. R., King, C. W., and Alves, A. I.: New improved Brazilian daily weather gridded data (1961–2020), International Journal of Climatology, 42, https://doi.org/10.1002/joc.7731, 2022.