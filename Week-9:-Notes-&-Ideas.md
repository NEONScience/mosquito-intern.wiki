### Ideas

* To get the knit to work faster with the `lag` function processing, store the `lag` output as an `rda/rds` file, and then read it into the knitted document. You can hide the code chunk that reads in the "already processed" data by indicating `echo=FALSE`. Readers will only see you "running" the lag function in the  static document
* For the id$HoursElapsed <- ifelse() chunk of code, try to break down the steps into individual lines to better help the reader understand what you are doing
* Avoid numeric indexing of columns whenever possible, as the dimensions of a data.frame can change over time (e.g. do `id$collectDate` vs `id[3]`)
* Check out Literate Programming as an inspiration for writing the tutorial: https://en.wikipedia.org/wiki/Literate_programming

### Notes

* Focus on text/code that moves from wrangling mosquito data > calculating richness > plotting richness > mapping richness
* Text on using the NEON API, RNOAA, and other ancillary functions are not part of the "core" tutorial (i.e. "how to work with NEON mosquito data", not "how to use all of these other functions")
* You can add "extensions" about NEON API and RNOAA in the last week if there's time