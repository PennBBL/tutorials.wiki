Author: Cedric Huchuan Xia    |    Date: Dec. 13, 2017.     |     Replicator: Antonia Kaczkurkin

## Goal
 To randomly split a sample with stratification by a variable of interest.

## Published examples
1. C.H.Xia, Z.Ma, R.Ciric, S.Gu, RF.Betzel, ME.Calkins, PA.Cook, A.GarciadelaGarza, T.Moore, D.Roalf, K.Ruparel, D.Wolf, RC.Gur, RE.Gur, C.Davatzikos, R.Shinohara, D.Bassett, T.Satterthwaite, “Linked dimensions of psychopathology and functional connectivity in brain networks,” _Nature Communications_, 2017, _under review_

2. Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (under review). Gestational age is dimensionally associated with structural brain network abnormalities in adolescence. _Manuscript under review at Cerebral Cortex_. 
†Denotes shared first authorship and equal contribution

## Input data
Type of the data needs to be a data frame of variables of interest. The dimensionality should be N x K, where N is the number of subjects or observations and K denotes the number of variables, such as age, sex, race and motion.

## Path to example input data
`/data/joy/BBL/tutorials/exampleData/sample_split/sample_split_data.csv`

## Code
`/data/joy/BBL/tutorials/code/sample_split/sample_split.R`.

## Syntax
Let's say we want to randomly split the n1601 PNC data into two subsamples but stratified with respect to overall psychopathology, with a one-third and two-thirds ratio.

The function to use is `createDataPartition`
1. **Load the package** `require('caret')`
2. **Load the data**: `toydata <- read.csv('/data/joy/BBL/tutorials/exampleData/sample_split_data.csv')`
3. **Split the data**: `sample_1_index <- createDataPartition(toydata$overall_psychopathology_4factor, p = 0.667, list =F,times=1)`
* Note: the actual input to `createDataPartition` is only the vector of interest, which is `overall_psychopathology_4factor` in this case. `p` is the ratio of the first sample. One can adjust `list` and `times` to achieve other desired splitting outcome. For details, please refer to the documentation, by `?creatDataPartition`
4. **Get subsamples**: 
`sample_1 <- toydata[sample_1_index,]` and. `sample_2 <- toydata[-sample_1_index,]`

## Output
Two data frames with randomly split samples stratified by overall psychopathology. Inspect `sample_1` and `sample_2` for yourself (for example, using histogram `hist`)