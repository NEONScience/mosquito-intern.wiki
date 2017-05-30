# Week 2: Lit Review & Exploratory data analysis
Topic: Latitudinal Gradient (Richness, Abundance)
* spatial autocorrelation, ranges diffs
* clean up lat/lon code
* looking at differences in year
* invasion of introduced mosquitoes (Aedes aegypti, Aedes albopictus)
* Elevator pitch: strictly theoretical, human health, ecological changes

### Code hints
* substr(trap$collectDate, 1, 4)
* plyr::ddply(trap,~site+year, summarize, mean_richness = mean(richness))

### Goals for the week
- [ ] Reading literature 
- [ ] Exploratory data analysis (lm linear regression; )
- [ ] Working Project Title Due May 31

Action items:
- [ ] Katie will add additional references about the phenomena to the [readings](https://github.com/NEONScience/mosquito-intern/wiki/Readings-&-Resources) folder/page
- [x] Loan Charlotte a copy of Darsie & Ward
- [ ] Get Charlotte TEMP/PRCP data for Week 3
- [ ] Get taxonTable with Ranges for Charlotte
