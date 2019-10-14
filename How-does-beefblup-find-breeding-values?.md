# How does `beefblup` find breeding values?

Expected Breeding Values (EBVs) (which are more often halved and published as Expected Progeny Differences [EPDs] or Predicted Transmitting Abilities [PTAs] in the United States) are generally found using Charles Henderson's linear mixed-model equations. Great, you say, what is that? I'm glad you asked...

## The basics of the linear mixed model

### The mathematical model

Every genetics textbook starts with the following equation

![\Large Figure 1. Phenotype equals genotype plus environment](https://latex.codecogs.com/svg.latex?%5Chuge%20P%3DG&plus;E)

Where:
- _P_ = phenotype
- _G_ = genotype (think: breeding value)
- _E_ = environmental factors

Now, we can't identify _every_ environmental factor that affects phenotype, but we can identify some of them, so let's substitute _E_ with some absolutes. A good place to start is the "contemporary group" listings for the trait of interest in the [BIF Guidelines], though for the purposes of this example, I'm only going to consider sex, and birth year.

![\Large Figure 2. Phenotype equals genotype plus year effect plus sex effect](https://latex.codecogs.com/svg.latex?%5Chuge%20P%3DG&plus;E_%7Byear%7D&plus;E_%7Bsex%7D)

Where:
- _E<sub>n</sub>_ is the effect of _n_ on the phenotype

Now let's say I want to find the weaning weight breeding value (_G_) of my favorite herd bull. I compile his stats, and then plug them into the equation and solve for G, right? Let's try that.

#### Calf Records

ID | Birth Year | Sex    | YW (kg)
-- | -          | -      | -
1  | 1990       | Male   | 354

![\Large Figure 3. Animal 1 Mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;354\textup{&space;kg}=G_{1}&plus;E_{1990}&plus;E_{male})

Hmm. I just realized I don't know any of those _E_ values. Come to think of it, I remember from math class that I will need as many equations as I have unknowns, so I will add equations for other animals that I have records for.

#### Calf Records

ID | Birth Year | Sex    | YW (kg)
-- | -          | -      | -
1  | 1990       | Male   | 354
2  | 1990       | Female | 251
3  | 1991       | Male   | 327
4  | 1991       | Female | 328
5  | 1991       | Male   | 301
6  | 1991       | Female | 270
7  | 1992       | Male   | 330

![\Large Figure 4. Animal 2 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;251\textup{&space;kg}=G_{2}&plus;E_{1990}&plus;E_{female})

![\Large Figure 5. Animal 3 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;327\textup{&space;kg}=G_{3}&plus;E_{1991}&plus;E_{male})

![\Large Figure 6. Animal 4 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;328\textup{&space;kg}=G_{4}&plus;E_{1991}&plus;E_{female})

![\Large Figure 7. Animal 5 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;301\textup{&space;kg}=G_{5}&plus;E_{1991}&plus;E_{male})

![\Large Figure 8. Animal 6 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;270\textup{&space;kg}=G_{6}&plus;E_{1991}&plus;E_{female})

![\Large Figure 9. Animal 7 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;330\textup{&space;kg}=G_{7}&plus;E_{1992}&plus;E_{male})

Drat! Every animal I added brings more variables into the system than it eliminates! In fact, since each cow brings in **at least** one term (_G<sub>n</sub>_), I will never be able to write enough equations to solve for _G_ numerically. I will have to use a different approach.

### The statistical model

Since I can never solve for _G_ directly, I will have to find some way to estimate it. I can switch to a statistical model and solve for _G_ that way. The caveat with a statistical model is that there will be some level of error, but so long as we know and can control the level of error, that will be better than not knowing _G_ at all.

Since we're switching into a statistical space, we should also switch the variables we're using. I'll rewrite the first equation as

![\Large Figure 10. Statistical mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;y=b&plus;u&plus;e)

Where:

- _y_ = Phenotype
- _b_ = Environment
- _u_ = Genotype
- _e_ = Error

Let's rewrite the equations.

![\Large Figure 11. Animal 1 Mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;354\textup{&space;kg}=u_{1}&plus;b_{1990}&plus;b_{male}&plus;e_{1})

![\Large Figure 12. Animal 2 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;251\textup{&space;kg}=u_{2}&plus;b_{1990}&plus;b_{female}&plus;e_{2})

![\Large Figure 13. Animal 3 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;327\textup{&space;kg}=u_{3}&plus;b_{1991}&plus;b_{male}&plus;e_{3})

![\Large Figure 14. Animal 4 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;328\textup{&space;kg}=u_{4}&plus;b_{1991}&plus;b_{female}&plus;e_{4})

![\Large Figure 15. Animal 5 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;301\textup{&space;kg}=u_{5}&plus;b_{1991}&plus;b_{male}&plus;e_{5})

![\Large Figure 16. Animal 6 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;270\textup{&space;kg}=u_{6}&plus;b_{1991}&plus;b_{female}&plus;e_{6})

![\Large Figure 17. Animal 7 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\huge&space;330\textup{&space;kg}=u_{7}&plus;b_{1992}&plus;b_{male}&plus;e_{7})

Statistical methods work best in matrix form, so I'm going to convert the set of equations above to a single matrix equation that means the exact same thing.

![\Large Figure 18. All animal mixed-model equation in broken matrix form](https://latex.codecogs.com/svg.latex?%5Cinline%20%5CLARGE%20%5Cbegin%7Bbmatrix%7D%20354%5Ctextup%7B%20kg%7D%5C%5C%20251%5Ctextup%7B%20kg%7D%5C%5C%20327%5Ctextup%7B%20kg%7D%5C%5C%20328%5Ctextup%7B%20kg%7D%5C%5C%20301%5Ctextup%7B%20kg%7D%5C%5C%20270%5Ctextup%7B%20kg%7D%5C%5C%20330%5Ctextup%7B%20kg%7D%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20u_%7B1%7D%5C%5C%20u_%7B2%7D%5C%5C%20u_%7B3%7D%5C%5C%20u_%7B4%7D%5C%5C%20u_%7B5%7D%5C%5C%20u_%7B6%7D%5C%5C%20u_%7B7%7D%5C%5C%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20b_%7B1990%7D%5C%5C%20b_%7B1990%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1992%7D%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20e_1%5C%5C%20e_2%5C%5C%20e_3%5C%5C%20e_4%5C%5C%20e_5%5C%5C%20e_6%5C%5C%20e_7%20%5Cend%7Bbmatrix%7D)

Now my hand is getting tired writing all those _b_ terms over and over again, so I'm going to use [the dot product] to condense this down.

#### Calf Records

ID | Sire | Dam | Birth Year | Sex    | YW (kg)
-- | -    | -   | -          | -      | -
1  | NA   | NA  | 1990       | Male   | 354
2  | NA   | NA  | 1990       | Female | 251
3  | 1    | NA  | 1991       | Male   | 327
4  | 1    | NA  | 1991       | Female | 328
5  | 1    | 2   | 1991       | Male   | 301
6  | NA   | 2   | 1991       | Female | 270
7  | NA   | NA  | 1992       | Male   | 330


[BIF Guidelines]: https://beefimprovement.org/wp-content/uploads/2018/03/BIFGuidelinesFinal_updated0318.pdf
[The Dot Product]: https://www.khanacademy.org/math/precalculus/x9e81a4f98389efdf:matrices/x9e81a4f98389efdf:multiplying-matrices-by-matrices/v/matrix-multiplication-intro