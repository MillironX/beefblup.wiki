# How does `beefblup` find breeding values?

Expected Breeding Values (EBVs) (which are more often halved and published as Expected Progeny Differences [EPDs] or Predicted Transmitting Abilities [PTAs] in the United States) are generally found using Charles Henderson's linear mixed-model equations. Great, you say, what is that? I'm glad you asked...

## The mathematical model

Every genetics textbook starts with the following equation

![\Large Figure 1. Phenotype equals genotype plus environment](https://latex.codecogs.com/svg.latex?P=G&plus;E)

Where:

- _P_ = phenotype
- _G_ = genotype (think: breeding value)
- _E_ = environmental factors

Now, we can't identify _every_ environmental factor that affects phenotype, but we can identify some of them, so let's substitute _E_ with some absolutes. A good place to start is the "contemporary group" listings for the trait of interest in the [BIF Guidelines], though for the purposes of this example, I'm only going to consider sex, and birth year.

![\Large Figure 2. Phenotype equals genotype plus year effect plus sex effect](https://latex.codecogs.com/svg.latex?P=G&plus;E_{year}&plus;E_{sex})

Where:

- _E<sub>n</sub>_ is the effect of _n_ on the phenotype

Now let's say I want to find the weaning weight breeding value (_G_) of my favorite herd bull. I compile his stats, and then plug them into the equation and solve for G, right? Let's try that.

### Calf Records

ID | Birth Year | Sex    | YW (kg)
-- | -          | -      | -
1  | 1990       | Male   | 354

![\Large Figure 3. Animal 1 Mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;\354\textup{&space;kg}=G_{1}&plus;E_{1990}&plus;E_{male})

Hmm. I just realized I don't know any of those _E_ values. Come to think of it, I remember from math class that I will need as many equations as I have unknowns, so I will add equations for other animals that I have records for.

### Calf Records

ID | Birth Year | Sex    | YW (kg)
-- | -          | -      | -
1  | 1990       | Male   | 354
2  | 1990       | Female | 251
3  | 1991       | Male   | 327
4  | 1991       | Female | 328
5  | 1991       | Male   | 301
6  | 1991       | Female | 270
7  | 1992       | Male   | 330

![\Large Figure 4. Animal 2 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;251\textup{&space;kg}=G_{2}&plus;E_{1990}&plus;E_{female})

![\Large Figure 5. Animal 3 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;327\textup{&space;kg}=G_{3}&plus;E_{1991}&plus;E_{male})

![\Large Figure 6. Animal 4 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;328\textup{&space;kg}=G_{4}&plus;E_{1991}&plus;E_{female})

![\Large Figure 7. Animal 5 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;301\textup{&space;kg}=G_{5}&plus;E_{1991}&plus;E_{male})

![\Large Figure 8. Animal 6 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;270\textup{&space;kg}=G_{6}&plus;E_{1991}&plus;E_{female})

![\Large Figure 9. Animal 7 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;330\textup{&space;kg}=G_{7}&plus;E_{1992}&plus;E_{male})

Drat! Every animal I added brings more variables into the system than it eliminates! In fact, since each cow brings in _at least_ one term (_G<sub>n</sub>_), I will never be able to write enough equations to solve for _G_ numerically. I will have to use a different approach.

## The statistical model: the setup

Since I can never solve for _G_ directly, I will have to find some way to estimate it. I can switch to a statistical model and solve for _G_ that way. The caveat with a statistical model is that there will be some level of error, but so long as we know and can control the level of error, that will be better than not knowing _G_ at all.

Since we're switching into a statistical space, we should also switch the variables we're using. I'll rewrite the first equation as

![\Large Figure 10. Statistical mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;y=b&plus;u&plus;e)

Where:

- _y_ = Phenotype
- _b_ = Environment
- _u_ = Genotype
- _e_ = Error

It's not as easy as simply substituting _b_ for every _E_ that we had above, however. The reason for that is that we must make the assumption that environment is a **fixed effect** and that genotype is a **random effect**. I'll go over why that is later, but for now, understand that we need to transform the environment terms and genotype terms separately.

We'll start with the environment terms.

## The statistical model: environment as fixed effects

To properly transform the equations, I will have to introduce  _b<sub>mean</sub>_ terms in each animal's equation. This is part of the fixed effect statistical assumption, and it will let us obtain a solution.

Here are the transformed equations:

![\Large Figure 11. Animal 1 Mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;354\textup{&space;kg}=u_{1}&plus;b_{mean}&plus;b_{1990}&plus;b_{male}&plus;e_{1})

![\Large Figure 12. Animal 2 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;251\textup{&space;kg}=u_{2}&plus;b_{mean}&plus;b_{1990}&plus;b_{female}&plus;e_{2})

![\Large Figure 13. Animal 3 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;327\textup{&space;kg}=u_{3}&plus;b_{mean}&plus;b_{1991}&plus;b_{male}&plus;e_{3})

![\Large Figure 14. Animal 4 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;328\textup{&space;kg}=u_{4}&plus;b_{mean}&plus;b_{1991}&plus;b_{female}&plus;e_{4})

![\Large Figure 15. Animal 5 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;301\textup{&space;kg}=u_{5}&plus;b_{mean}&plus;b_{1991}&plus;b_{male}&plus;e_{5})

![\Large Figure 16. Animal 6 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;270\textup{&space;kg}=u_{6}&plus;b_{mean}&plus;b_{1991}&plus;b_{female}&plus;e_{6})

![\Large Figure 17. Animal 7 mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;330\textup{&space;kg}=u_{7}&plus;b_{mean}&plus;b_{1992}&plus;b_{male}&plus;e_{7})

Statistical methods work best in matrix form, so I'm going to convert the set of equations above to a single matrix equation that means the exact same thing.

![\Large Figure 18. All animal mixed-model equation in broken matrix form](https://latex.codecogs.com/svg.latex?%5Cinline%20%5CNORMAL%20%5Cbegin%7Bbmatrix%7D%20354%5Ctextup%7B%20kg%7D%5C%5C%20251%5Ctextup%7B%20kg%7D%5C%5C%20327%5Ctextup%7B%20kg%7D%5C%5C%20328%5Ctextup%7B%20kg%7D%5C%5C%20301%5Ctextup%7B%20kg%7D%5C%5C%20270%5Ctextup%7B%20kg%7D%5C%5C%20330%5Ctextup%7B%20kg%7D%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20u_%7B1%7D%5C%5C%20u_%7B2%7D%5C%5C%20u_%7B3%7D%5C%5C%20u_%7B4%7D%5C%5C%20u_%7B5%7D%5C%5C%20u_%7B6%7D%5C%5C%20u_%7B7%7D%5C%5C%20%5Cend%7Bbmatrix%7D%20&plus;b_%7Bmean%7D&plus;%20%5Cbegin%7Bbmatrix%7D%20b_%7B1990%7D%5C%5C%20b_%7B1990%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1992%7D%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20b_%7Bmale%7D%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20e_1%5C%5C%20e_2%5C%5C%20e_3%5C%5C%20e_4%5C%5C%20e_5%5C%5C%20e_6%5C%5C%20e_7%20%5Cend%7Bbmatrix%7D)

That's a nice equation, but now my hand is getting tired writing all those _b_ terms over and over again, so I'm going to use [the dot product] to condense this down.

![\Large Figure 19. All animal mixed-model equation with condensed fixed-effect matrix](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%20354%5Ctextup%7B%20kg%7D%5C%5C%20251%5Ctextup%7B%20kg%7D%5C%5C%20327%5Ctextup%7B%20kg%7D%5C%5C%20328%5Ctextup%7B%20kg%7D%5C%5C%20301%5Ctextup%7B%20kg%7D%5C%5C%20270%5Ctextup%7B%20kg%7D%5C%5C%20330%5Ctextup%7B%20kg%7D%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20u_1%5C%5C%20u_2%5C%5C%20u_3%5C%5C%20u_4%5C%5C%20u_5%5C%5C%20u_6%5C%5C%20u_7%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%201%261%260%260%261%260%5C%5C%201%261%260%260%260%261%5C%5C%201%260%261%260%261%260%5C%5C%201%260%261%260%260%261%5C%5C%201%260%261%260%261%260%5C%5C%201%260%261%260%260%261%5C%5C%201%260%260%261%261%260%20%5Cend%7Bbmatrix%7D%20%5Cbegin%7Bbmatrix%7D%20b_%7Bmean%7D%5C%5C%20b_%7B1990%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7B1992%7D%5C%5C%20b_%7Bmale%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20e_1%5C%5C%20e_2%5C%5C%20e_3%5C%5C%20e_4%5C%5C%20e_5%5C%5C%20e_6%5C%5C%20e_7%20%5Cend%7Bbmatrix%7D)

That matrix in the middle with all the zeros and ones is called the **incidence matrix**, and essentially reads like a table with each row corresponding to an animal, and each column corresponding to a fixed effect. For brevity, we'll just call it _**X**_, though. One indicates that the animal and effect go together, and zero means they don't. For our record, we could write a table to go with _**X**_, and it would look like this:

Animal | mean | 1990 | 1991 | 1992 | male | female
--     | -    | -    | -    | -    | -    | -
1      | yes  | yes  | no   | no   | yes  | no
2      | yes  | yes  | no   | no   | no   | yes
3      | yes  | no   | yes  | no   | yes  | no
4      | yes  | no   | yes  | no   | no   | yes
5      | yes  | no   | yes  | no   | yes  | no
6      | yes  | no   | yes  | no   | no   | yes
7      | yes  | no   | no   | yes  | yes  | no

Now that we have _**X**_, we have the ability to start making changes to allow us to solve for _u_. Immediately, we see that _**X**_ is **singular**, meaning it can't be solved directly. We kind of already knw that, but now we can quantify it. We calculate the [rank of _**X**_], and find that there is only enough information contained in it to solve for 4 variables, which means we need to eliminate two columns.

There are several ways to effectively eliminate fixed effects in this type of system, but one of the simplest and the most common methods is to declare a **base population**, and lump the fixed effects of animals within the base population into the mean fixed effect. Note that it is possible to declare a base population that has no animals in it, but that gives weird results. For this example, we'll follow the convention built into `beefblup` and pick the last occuring form of each variable.

### Base population

<dl>
<dt>Year</dt>
<dd>1992</dd>

<dt>Sex</dt>
<dd>Male</dd>
</dl>

Now in order to use the base population, we simply drop the columns representing conformity with the traits in the base population from _**X**_.  Our new equation looks like

![\Large Figure 20. All animal mixed-model equation with condensed fixed-effect matrix for base population](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%20354%5Ctextup%7B%20kg%7D%5C%5C%20251%5Ctextup%7B%20kg%7D%5C%5C%20327%5Ctextup%7B%20kg%7D%5C%5C%20328%5Ctextup%7B%20kg%7D%5C%5C%20301%5Ctextup%7B%20kg%7D%5C%5C%20270%5Ctextup%7B%20kg%7D%5C%5C%20330%5Ctextup%7B%20kg%7D%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20u_1%5C%5C%20u_2%5C%5C%20u_3%5C%5C%20u_4%5C%5C%20u_5%5C%5C%20u_6%5C%5C%20u_7%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%201%261%260%260%5C%5C%201%261%260%261%5C%5C%201%260%261%260%5C%5C%201%260%261%261%5C%5C%201%260%261%260%5C%5C%201%260%261%261%5C%5C%201%260%260%260%20%5Cend%7Bbmatrix%7D%20%5Cbegin%7Bbmatrix%7D%20b_%7Bmean%7D%5C%5C%20b_%7B1990%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cbegin%7Bbmatrix%7D%20e_1%5C%5C%20e_2%5C%5C%20e_3%5C%5C%20e_4%5C%5C%20e_5%5C%5C%20e_6%5C%5C%20e_7%20%5Cend%7Bbmatrix%7D)

And the table for humans to understand:

Animal | mean | 1990 | 1991 | female
--     | -    | -    | -    | -
1      | yes  | yes  | no   | no
2      | yes  | yes  | no   | yes
3      | yes  | no   | yes  | no
4      | yes  | no   | yes  | yes
5      | yes  | no   | yes  | no
6      | yes  | no   | yes  | yes
7      | yes  | no   | no   | no

Even though each animal is said to participate in the mean, the result for the mean will now actually be the average of the base population. Math is weird sometimes.

Double-checking, the rank of _**X**_ is still 4, so we can solve for the average of the base population, and the effect of being born in 1990, the effect of being born in 1991, and the effect of being female (although I think [Calvin already has an idea about that one]).

Whew! That was some transformation. We still haven't constrained this model enough to solve it, though. Now on to the genotype.

## The statistical model: genotype as random effect

Remember I said above that genotype was a **random effect**? Statisticians say "_a random effect is an effect that influences the variance and not the mean of the observation in question._" I'm not sure exactly what that means or how that is applicable to genotype, but it does let us add an additional constraint to our model.

The basic gist of genetics is that organisms that are related to one another are similar to one another. Based on a pedigree, we can even say how related to one another animals are, and quantify that as the amount that the genotype terms should be allowed to vary between related animals.

We'll need a pedigree for our animals:

### Calf Records

ID | Sire | Dam | Birth Year | Sex    | YW (kg)
-- | -    | -   | -          | -      | -
1  | NA   | NA  | 1990       | Male   | 354
2  | NA   | NA  | 1990       | Female | 251
3  | 1    | NA  | 1991       | Male   | 327
4  | 1    | NA  | 1991       | Female | 328
5  | 1    | 2   | 1991       | Male   | 301
6  | NA   | 2   | 1991       | Female | 270
7  | NA   | NA  | 1992       | Male   | 330

Now, because cows sexually reproduce, the genotype of one animal is halfway the same as that of either parent.<sup>[a](#a)</sup> It should go without saying that each animal's genotype is identical to that of itself. From this we can then find the numerical multiplier for any relative (grandparent = 1/4, full sibling = 1, half sibling = 1/2, etc.). Let's write those values down in a table.

ID | 1   | 2   | 3   | 4   | 5   | 6   | 7
-- | -   | -   | -   | -   | -   | -   | -
1  | 1   | 0   | 1/2 | 1/2 | 1/2 | 0   | 0
2  | 0   | 1   | 0   | 0   | 1/2 | 1/2 | 0
3  | 1/2 | 0   | 1   | 1/4 | 1/4 | 0   | 0
4  | 1/2 | 0   | 1/4 | 1   | 1/4 | 0   | 0
5  | 1/2 | 1/2 | 1/4 | 1/4 | 1   | 1/4 | 0
6  | 0   | 1/2 | 0   | 0   | 1/4 | 1   | 0
7  | 0   | 0   | 0   | 0   | 0   | 0   | 1

Hmm. All those numbers look suspiciously like a matrix. Why don't I put them into a matrix called _**A**_?

![\Large Figure 21. Additive Relationship Matrix](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%201%260%26%5Cfrac%7B1%7D%7B2%7D%26%5Cfrac%7B1%7D%7B2%7D%26%5Cfrac%7B1%7D%7B2%7D%260%260%5C%5C%200%261%260%260%26%5Cfrac%7B1%7D%7B2%7D%26%5Cfrac%7B1%7D%7B2%7D%260%5C%5C%20%5Cfrac%7B1%7D%7B2%7D%260%261%26%5Cfrac%7B1%7D%7B4%7D%26%5Cfrac%7B1%7D%7B4%7D%260%260%5C%5C%20%5Cfrac%7B1%7D%7B2%7D%260%26%5Cfrac%7B1%7D%7B4%7D%261%26%5Cfrac%7B1%7D%7B4%7D%260%260%5C%5C%20%5Cfrac%7B1%7D%7B2%7D%26%5Cfrac%7B1%7D%7B2%7D%26%5Cfrac%7B1%7D%7B4%7D%26%5Cfrac%7B1%7D%7B4%7D%261%26%5Cfrac%7B1%7D%7B4%7D%260%5C%5C%200%260%260%260%260%260%261%20%5Cend%7Bbmatrix%7D)

Now I'm going to take the matrix with all of the _u_ values, and call it _**μ**_. To quantify the idea of genetic relationship, I will then say that

![\Large Figure 22. Variance relationship](https://latex.codecogs.com/svg.latex?\textup{var}(\mu)=\mathbf{A}\sigma_{\mu}^{2})

Where:

- _**A**_ = the relationship matrix defined above
- _σ<sub>μ</sub><sup>2</sup>_ = the standard deviation of all the genotypes

To fully constrain the system, I have to make two more assumptions: 1) that the error term in each animal's equation is independent from all other error terms, and 2) that the error term for each animal is independent from the value of the genotype. I will call the matrix holding the _e_ values _**ε**_ and then say

![\Large Figure 23. Error Variance Constraint 1](https://latex.codecogs.com/svg.latex?\textup{var}(\varepsilon)=\mathbf{I}\sigma_{\varepsilon}^{2})

![\Large Figure 24. Error Variance Constrain 2](https://latex.codecogs.com/svg.latex?\textup{cov}(\mu,\varepsilon)=\textup{cov}(\varepsilon,\mu)=0)

Substituting in the matrix names, our equation now looks like

![\Large Figure 25. Nearly complete mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%20354%5Ctextup%7B%20kg%7D%5C%5C%20251%5Ctextup%7B%20kg%7D%5C%5C%20327%5Ctextup%7B%20kg%7D%5C%5C%20328%5Ctextup%7B%20kg%7D%5C%5C%20301%5Ctextup%7B%20kg%7D%5C%5C%20270%5Ctextup%7B%20kg%7D%5C%5C%20330%5Ctextup%7B%20kg%7D%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cmu%20&plus;%20X%20%5Cbegin%7Bbmatrix%7D%20b_%7Bmean%7D%5C%5C%20b_%7B1990%7D%5C%5C%20b_%7B1991%7D%5C%5C%20b_%7Bfemale%7D%5C%5C%20%5Cend%7Bbmatrix%7D%20&plus;%20%5Cvarepsilon)

We are going to make three changes to this equation before we are ready to solve it, but they are cosmetic details for this example.

1. Call the matrix on the left side of the equation _**Y**_ (sometimes it's called the **matrix of observations**)
2. Multiply _**μ**_ by an identity matrix called _**Z**_. Multiplying by the identity matrix is the matrix form of multiplying by one, so nothing changes, but if we later want to find one animal's genetic effect on another animal's performance (e.g. a **maternal effects model**), we can alter _**Z**_ to allow that/
3. Call the matrix with all the _b_ values _**β**_.

With all these changes, we now have

![\Large Figure 26. Canonical Form of mixed-model equation](https://latex.codecogs.com/svg.latex?\inline&space;Y=Z\mu&plus;X\beta&plus;\varepsilon)

This is the canonical form of the mixed-model equation, and the form that Charles Henderson used to first predict breeding values of livestock.

## Solving the equations

Henderson proved that the mixed-model equation can be solved by the following:

![\Large Figure 27. Solution to mixed-model equation](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Cbegin%7Bbmatrix%7D%20%5Chat%7B%5Cbeta%7D%5C%5C%20%5Chat%7B%5Cmu%7D%20%5Cend%7Bbmatrix%7D%20%3D%5Cbegin%7Bbmatrix%7D%20X%27X%26X%27Z%5C%5C%20Z%27X%26Z%27Z&plus;A%5E%7B-1%7D%5Clambda%20%5Cend%7Bbmatrix%7D%5E%7B-1%7D%20%5Cbegin%7Bbmatrix%7D%20X%27Y%5C%5C%20Z%27Y%20%5Cend%7Bbmatrix%7D)

Where

- The variables with hats are the statistical estimates of their mixed-model counterparts
  - The predicted value of _**μ**_ is called the _Best Linear Unbiased Predictor_ or _BLUP_
  - The estimated value of _**β**_ is called the _Best Linear Unbiased Estimate_ or _BLUE_
- ' is the transpose operator
- λ is a single real number that is a function of the heritability for the trait being predicted. It can be left out in many cases (λ = 1).
  - λ = (1-h<sup>2</sup>)/h<sup>2</sup>

What happened to

## Footnotes

### a

An animal **can** share its genome with itself by a factor of more than one: that's called inbreeding! We can account for this, and `beefblup` does as it calculates _**A**_. This is an area that actually merits a good deal of study: see chapter 2 of _Linear Models for the Prediction of Animal Breeding Values_ by Raphael A. Mrode (ISBN 978 1 78064 391 5).

[BIF Guidelines]: https://beefimprovement.org/wp-content/uploads/2018/03/BIFGuidelinesFinal_updated0318.pdf
[The Dot Product]: https://www.khanacademy.org/math/precalculus/x9e81a4f98389efdf:matrices/x9e81a4f98389efdf:multiplying-matrices-by-matrices/v/matrix-multiplication-intro
[rank of _**X**_]: https://math.stackexchange.com/a/2080577
[Calvin already has an idea about that one]: https://www.gocomics.com/calvinandhobbes/1992/12/02