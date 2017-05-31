# Week 2: Lit Review & Exploratory data analysis
Topic: Latitudinal Gradient (Richness, Abundance)
* spatial autocorrelation, ranges diffs
* clean up lat/lon code
* looking at differences in year
* invasion of introduced mosquitoes (Aedes aegypti, Aedes albopictus)
* Elevator pitch: strictly theoretical, human health, ecological changes

### Code hints
* `substr(trap$collectDate, 1, 4)`
* `plyr::ddply(trap,~site+year, summarize, mean_richness = mean(richness))`
* use `merge(first_df, second_df, first_df_column, second_df_column)` to join data across data frames (dplyr also has join functions e.g. `dplyr::left_join()`)
    * You will use joins frequently when working with data, here are some brief references: 
        * http://www.sql-join.com/sql-join-types/
        * https://cran.r-project.org/web/packages/dplyr/vignettes/two-table.html
        * Why using joins, rather than loops, can be more efficient: https://stackoverflow.com/questions/7208755/which-is-more-efficient-a-sql-join-or-nested-php-loop
        * Merge/Join algorithmic theory: http://www.madeiradata.com/loop-hash-and-merge-join-types/
* Merge data across columns per row by creating a 'composite column' (to get lat/long values in one column): `latlong$new_lat <- ifelse(latlong$pdaLat=="", latlong$pdaLat, latlong$latitude)`

### Goals for the week
- [ ] Reading literature 
- [ ] Exploratory data analysis (lm linear regression; )
- [x] Working Project Title Due May 31 (Latitudinal Gradients in Mosquito Species Richness: Contributing Factors and Changes Over Time)

Action items:
- [ ] Katie will add additional references about the phenomena to the [readings](https://github.com/NEONScience/mosquito-intern/wiki/Readings-&-Resources) folder/page
- [x] Loan Charlotte a copy of Darsie & Ward
- [ ] Get Charlotte TEMP/PRCP data for Week 3
- [ ] Get taxonTable with Ranges for Charlotte
