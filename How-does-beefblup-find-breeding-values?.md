# How does `beefblup` find breeding values?

Expected Breeding Values (EBVs) (which are more often halved and published as Expected Progeny Differences [EPDs] or Predicted Transmitting Abilities [PTAs] in the United States) are generally found using Charles Henderson's linear mixed-model equations. Great, you say, what is that? I'm glad you asked...

## The basics of the linear mixed model

Every genetics textbook starts with the following meaningless equation

![\Large Figure 1. Phenotype equals genotype plus environment](https://latex.codecogs.com/svg.latex?%5Chuge%20P%3DG&plus;E)

Where:
- _P_ = phenotype
- _G_ = genotype (think: breeding value)
- _E_ = environmental factors

Now, we can't identify _every_ environmental factor that affects phenotype, but we can identify some of them, so let's substitute _E_ with some absolutes.

![\Large Figure 2. Phenotype equals genotype plus year effect plus season effect plus age-of-dam effect plus herd effect plus sex effect plus breed effect plus error](https://latex.codecogs.com/svg.latex?%5Chuge%20P%3DG&plus;E_%7Byear%7D&plus;E_%7Bseason%7D&plus;E_%7BAOD%7D&plus;E_%7Bherd%7D&plus;E_%7Bsex%7D&plus;E_%7Bbreed%7D)

Where:
- _E<sub>n</sub>_ is the effect of _n_ on the phenotype

Now let's say I want to find the breeding value (_G_) of a great-looking bull calf that was born this year. I compile his stats, and then plug them into the equation and solve for G, right? Let's try that.

    ----    Calf Record    ----
    ID:           Perfection
    Birth Weight: 70 lbs
    Year:         2018
    Season:       Spring
    Age of Dam:   4 yrs
    Herd:         Milliron X
    Sex:          Male
    Breed:        Irish Black

![\Large Figure 3. Perfection Bull Calf Mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2070%5Ctextup%7Blbs%7D%3DG_%7BPerfection%7D&plus;E_%7B2018%7D&plus;E_%7Bspring%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

Hmm. I just realized I don't know any of those _E_ values. Come to think of it, I remember from math class that I will need as many equations as I have unknowns, so I grab six other calves' records, and write their equations.

    ----    Calf Records    ----
    ID:           Prime          Completion     Excellence     Fulfillment    Ecstasy       Mistake
    Birth Weight: 72 lbs         80 lbs         73 lbs         76 lbs         69 lbs        80 lbs
    Year:         2018           2018           2017           2018           2018          2018
    Season:       Spring         Fall           Spring         Spring         Spring        Spring
    Age of Dam:   5 yrs          4 yrs          4 yrs          4 yrs          4 yrs         4 yrs
    Herd:         Milliron X     Milliron X     Milliron X     Neighbor       Milliron X    Milliron X
    Sex:          Male           Male           Male           Male           Female        Male
    Breed:        Irish Black    Irish Black    Irish Black    Irish Black    Irish Black   Angus Cross

![\Large Figure 4. Prime calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2072%5Ctextup%7Blbs%7D%3DG_%7BPrime%7D&plus;E_%7B2018%7D&plus;E_%7Bspring%7D&plus;E_%7B5%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

![\Large Figure 5. Completion calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2080%5Ctextup%7Blbs%7D%3DG_%7BCompletion%7D&plus;E_%7B2018%7D&plus;E_%7Bfall%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

![\Large Figure 6. Excellence calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2073%5Ctextup%7Blbs%7D%3DG_%7BExcellence%7D&plus;E_%7B2017%7D&plus;E_%7Bspring%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

![\Large Figure 7. Fulfillment calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2076%5Ctextup%7Blbs%7D%3DG_%7BFulfillment%7D&plus;E_%7B2018%7D&plus;E_%7Bspring%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

![\Large Figure 8. Ecstasy calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2069%5Ctextup%7Blbs%7D%3DG_%7BEcstasy%7D&plus;E_%7B2018%7D&plus;E_%7Bspring%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bfemale%7D&plus;E_%7BIrish%5C%2C%20Black%7D)

![\Large Figure 9. Mistake calf's mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Chuge%2080%5Ctextup%7Blbs%7D%3DG_%7BMistake%7D&plus;E_%7B2018%7D&plus;E_%7Bspring%7D&plus;E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D&plus;E_%7BMilliron%5C%2C%20X%7D&plus;E_%7Bmale%7D&plus;E_%7BAngus%5C%2C%20Cross%7D)

Drat! Every calf I added brings more variables into the system than it eliminates! Darn cows! Don't they know that they need to have calves in specific patterns? Who bred them like this?

Let's at least clean up the equations a little bit. I can use matrix algebra to write all those equations compactly as

![\Large Figure 10. Mixed-model equations in matrix form](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%5C70%5Ctextup%7Blbs%7D%5C%5C72%5Ctextup%7Blbs%7D%5C%5C%5C80%5Ctextup%7Blbs%7D%5C%5C%5C76%5Ctextup%7Blbs%7D%5C%5C%5C69%5Ctextup%7Blbs%7D%5C%5C%5C80%5Ctextup%7Blbs%7D%5C%5C%5Cend%7Bbmatrix%7D%3D%20%5Cbegin%7Bbmatrix%7D%5C%20G_%7BPerfection%7D%5C%5C%5C%20G_%7BPrime%7D%5C%5C%5C%20G_%7BCompletion%7D%5C%5C%5C%20G_%7BExcellence%7D%5C%5C%5C%20G_%7BEcstasy%7D%5C%5C%5C%20G_%7BMistake%7D%5C%5C%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%5C%20E_%7B2018%7D%5C%5C%5C%20E_%7B2018%7D%5C%5C%5C%20E_%7B2018%7D%5C%5C%5C%20E_%7B2017%7D%5C%5C%5C%20E_%7B2018%7D%5C%5C%5C%20E_%7B2018%7D%5C%5C%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%5C%20E_%7Bspring%7D%5C%5C%5C%20E_%7Bspring%7D%5C%5C%5C%20E_%7Bfall%7D%5C%5C%5C%20E_%7Bspring%7D%5C%5C%5C%20E_%7Bspring%7D%5C%5C%5C%20E_%7Bspring%7D%5C%5C%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%5C%20E_%7B5%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5C%20E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5C%20E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5C%20E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5C%20E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5C%20E_%7B4%5C%2C%20yr%5C%2C%20old%5C%2C%20dam%7D%5C%5C%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%5C%20E_%7BMillion%5C%2C%20X%7D%5C%5C%5C%20E_%7BMillion%5C%2C%20X%7D%5C%5C%5C%20E_%7BMillion%5C%2C%20X%7D%5C%5C%5C%20E_%7BMilliron%5C%2C%20X%7D%5C%5C%5C%20E_%7BNeighbor%7D%5C%5C%5C%20E_%7BMillion%5C%2C%20X%7D%5C%5C%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%20%5C%20E_%7Bmale%7D%5C%5C%5C%20E_%7Bmale%7D%5C%5C%5C%20E_%7Bmale%7D%5C%5C%5C%20E_%7Bmale%7D%5C%5C%5C%20E_%7Bfemale%7D%5C%5C%5C%20E_%7Bmale%7D%5C%5C%20%5Cend%7Bbmatrix%7D&plus;%5Cbegin%7Bbmatrix%7D%5C%20E_%7BIB%7D%5C%5C%5C%20E_%7BIB%7D%5C%5C%5C%20E_%7BIB%7D%5C%5C%5C%20E_%7BIB%7D%5C%5C%20%5C%20E_%7BIB%7D%5C%5C%5C%20E_%7BANX%7D%5C%5C%5Cend%7Bbmatrix%7D)