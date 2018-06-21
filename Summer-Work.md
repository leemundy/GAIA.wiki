###  Follow up of the 2018 GAIA extinction summer project

#### June 21st Thursday 
##### Kevin   
- So far, it appears that the star that I randomly select greatly affects how well my fit function works. As I have been testing, I will get one star where the function computes the correct extinction and color, but the next star is completely wrong. I am now going to figure out a way to see if the stars that do not fit correctly are outliers. 
- I decided to filter out the outliers when I created new templates. When I did this, my fit function appeared to be working much better. One unusual behavior I have noticed with it is that the function is much more accurate at lower extinction values. If I test it at higher extinctions, the function can be off by roughly +- 2 Mag, while lower extinctions are around +-0.3 mag. I will continue to investigate.  
- I made significant progress on my fitting function. One detail that I initially forgot was that the coefficient values that Isabelle provided to me where for main sequence stars only. When I was testing the function, I allowed a large quantity of stars outside of the main sequence line to test and build my initial templates with no extinction. Once I filtered only Main-Sequence Stars, My fit function appears to be finding the correct extinction and G-K color. I will test this function for a large portion of stars to truly measure the accuracy of it. 
- I am also working on building a plot to have the Av on the X-axis and G-K on the Y-axis. This will allow me to understand how well it is fitting.
#### June 20st Wednesday 
##### Kevin  
- I began to figure out ways to develop the software to compute the G-K color and extinction value for stars. I began by building three tables. Each table was a set of Templates with G-K colors in the range provided in the G_K_int values inside Isabelle's theoretical extinction. Each table represent bright, faint, and giant templates. It is organized as a python dictionary, so if you call up an extinction value of 0.0 for the bright template table, all templates corresponding to zero extinction will be called, and if you choose an extinction of 5.0, all templates with 5 extinction will be called ect.  
- The formula used to compute these extinction values was (G-X)_obs = (G-X)_i + (A_g - A_x)   where X is one of the bands, 'obs' is the observed color, and 'i' is the intrinsic color.
- I tested out my fit function by randomly selecting a star from the catalog of stars that were less than 144 pc away, so no extinction. 
- I spent several hours testing out the code by applying extinction to random stars using Isabelle's extinction table. There were several occasions where the function computed the correct extinction and correct G-K color of the initial star, but there were also several occasions where it would compute a completely incorrect extinction and G-K color. 
- I suspect that it may depend on the random star that I choose from the catalog, but I will continue to test the function. 

#### June 18th Monday 
##### Kevin  
- I performed similar Reduced Chi Squared Tests on Faint and bright templates, but instead using a combined error between the templates and error in the star's magnitude. 
- I believe that using this new combined error may have solved the issue regarding the Asymmetric behavior in the fits. As usual, bright stars fit the bright templates well, while the faint stars did not fit very well (median Reduced Chi Squared was greater than 20). For the faint templates, bright stars had a median reduced Chi squared greater than 100, which suggests that they do not fit very well. When I was fitting the faint stars to the faint templates, their median reduced Chi Squared values was 40. It is not excellent, but it is much better than the bright star values. 
- Also, for both sets of tests, the distribution shapes were much different. 


#### June 14th Thursday 
##### Kevin  
- Today, I talked with Lee and the uncertainties I was calculating for the GAIA bands were too small. I corrected this issue by using a different formula to find the errors, and setting a limiting error value for G, GR, and GB. These corrections did not improve the reduced Chi Squared values that I was calculating. They were still ranging from 3-6 for strong fits in the overall distribution. 
- I spent time trying to figure out why the reduced Chi Squared values were larger than 1. The functions that I am using appear to be behaving exactly as I want them to.
- To reduce the reduced Chi Squared values, I decreased the template bin size to 0.01, and noticed an initial decrease in the reduced Chi Squared values. 
- I went a step further by removing spurious stars and re-creating the templates. I ended up getting a mean reduced Chi Squared value of ~1.6 and a median reduced Chi squared value of 1.03. (These tests were for Bright Stars fitted to bright templates.)

#### June 11th Monday 
##### Kevin  
- I performed new round of tests to compare the differences between the Bright Star and Faint Star Templates. 
- Last time, I simply compared the Reduced X^2 distributions between the fits for each template; today, I wanted to compare how well each group of stars found the correct G-K template color. 
- For Bright Stars fitted to bright templates, the relationship between star color and assigned template color was quite linear, which illustrates a strong fit. When I plotted the same relationship for faint stars, there was still a linear relation, but it possessed much more variability.  
-I also created histograms of the difference between star color and template color. If the value is zero, then it means that the star found the correct template. For Bright Stars, there was a sharp peak between 0.0 and 0.03 meaning that a majority of the stars found the correct template. There were also two smaller bumps at -0.03 and 0.00 and 0.03-0.06. These bumps simply mean that a few stars found templates that were off by one. The histograms for faint stars had many more bumps at greater values, which suggests that they did not fit as well. 

#### June 8th Friday 
##### Kevin  
- Finalized the comparison tests between Bright and Faint Star Templates. For my updated reduced X^2 tests, I broke the tests into two G-K regions: 1-2 & 2-4. I plotted initial distributions containing spurious stars for both regions, and I removed stars that had a Reduced X^2 value greater than 5.0 from both the Bright stars and Faint Stars. Once the new distributions were created, I built new templates and fitted the new groups of bright and faint stars to them. 
- When I fitted bright and faint stars to the new **Faint Star templates**, there was a noticeable difference in the distributions for both 1-2 and 2-4 G-K. For **1-2 G-K**, the Mean Reduced Chi Squared value was 0.795 for Bright star fits, and 1.25 for Faint Star Fits. The mean values appear to be similar, but the histogram distributions have different shapes. For **2-4 G-K**, the Mean Reduced Chi Squared value for Bright Star Fits was 0.98 and 1.28 for Faint Star Fits. Again, the mean values do not suggest a strong difference between the two, but their distributions have even more different shapes.
- One detail I have noticed with the Faint Star templates is that faint stars do not fit exactly the way I would expect. The mean Reduced X^2 values for these fitted stars are always around 1, but their distributions have a tail that stretches to greater reduced X^2 values. I believe this is an effect from the the number of faint stars available in each G-K region. The tail is most prominent in the 1-2 G-K region because there are much fewer stars present. For the 2-4 G-K region, there are more stars to fill each G-K bin, but most stars are located between 3-4 G-K. 
- I performed the same tests for **Bright Star Templates** and received similar results. After removing all spurious stars and building new templates for **1-2 G-K**, the Mean Reduced X^2 value for Bright Star Fits was 1.21 and 8.98 for Faint Star fits. This is a dramatic difference in Mean values, and the distributions are completely different. For **2-4 G-K**, the mean reduced Chi squared value was 1.2 for Bright Star Fits and 2.2 for Faint Star Fits. The mean is doubled for faint stars, and the distributions have some similarities, but they are still noticeably different. 
- For my earlier tests, when I fitted bright and faint stars to the bright star templates, I did not see any difference between the reduced Chi Squared values; I only found a difference when fitting to the faint star templates. Now, I see a noticeable difference when fitting to both faint star and bright star templates 

#### June 6th Wednesday 
##### Kevin  
- After a discussion with Isabelle, I am adding an extra detail to my comparison between the Bright Stars (G_abs < 10.0) and Dim Stars (G_abs > 10.0). There will be a limiting G-K value for each pool of stars. Since I determined yesterday that there are enough stars to fit the 0.03 bins > 1 G-K, I am selecting the bright and dim stars from a region of 1-4 G-K. When I created the two subsets of stars, there were 296527 Bright Stars and 279660 Dim Stars, so neither region dominates the other. 
- After a first round of Chi Squared tests, when I attempted to fit the two groups of stars onto the two sets of templates, I had opposite results. When I tried to fit both group of stars onto the Bright Star templates, The Reduced Chi Squared distributions were equal. When I tried to fit onto the Dim Star templates, the reduced Chi Squared Distributions were noticeably different. I will double check to make sure there was no unforeseen bug in my script.
- I also did a comparison by subtracting the two sets of templates from each other and comparing the difference value to the standard errors of the templates. I computed the percentage of individual template bins being significantly different, and I received results showing that the templates were different roughly ~90%, but the K band template bins were only different ~50% of the time. This result agrees with the first Chi Squared result were the templates appeared to be different, but I want to also double check this script as well

#### June 5th Tuesday 
##### Kevin  
- I came to a conclusion that the G-K interval 0.03 is a strong choice to use for the bin sizes of our templates. 
- For bins with less than ~500 stars, certain color bins for each template have larger standard deviation in the mean than the 0.03 bin separation. As long as there are enough stars in each bin, the templates behave fine, and the STD in the mean remains smaller than the color spacing of each template.  
- I began to compare Templates that were built by bright stars (G abs < 10.0) and Templates built by using all of the stars in the catalog. Once all templates were built, I attempted to fit all stars to both templates and compared their reduced Chi Squared distributions. It appears that the templates built with the bright stars had a distribution closer to 1.  
- I also began a comparison test by subtracting the two groups templates by subtracting each bin individually. If there is no difference between the templates, this difference should be 0. To see how well these difference values agreed with 0, I performed Chi squared tests, however I did not finish this procedure. 

#### June 4th Monday 
##### Kevin  
- I was able to decrease the variability in the star color versus template color plot by decreasing the bin size. (See notebook 'StarFitting' for plot.)  
- After creating a heatmap of the plot described before, the flat region of stars that do not behave linearly are not visible. This indicates that there is a small amount of stars behaving this way; I am investigating these stars by checking their Chi2 values.
- When I investigated the stars that do not appear to fit the templates well and fall flat on the curve I have described before, I determined that their reduced Chi Squared values are larger than those that fall along the linear curve. The Mean reduced Chi Squared along the linear curve is ~1.01, and the Mean Chi Squared along the flat line is ~13.0. 

#### June 1st Friday 
##### Kevin  
- Successfully added a new feature to Roxana's Template function. You can now manually select which bands you want to see plotted on the SEDs. I ran through multiple tests, and it appears to work for any group of bands.  
- Created a star fitting function using a reduced Chi Squared procedure. When I attempted to fit all of the stars in the catalog, I ran into the following issues:  
   - There is a large quantity of stars that have 'nan' values in certain bands. 
   - I plotted the G-K bin color of the star (Where I defined a certain number of color bin values) and the best fit
     template G-K color. These values should be equivalent if they are fitted correctly. There appeared to be a linear 
     relationship, however, there was a dispersion of roughly 1.0 in the difference between the two fitted G-K colors. 
   - In the same plot described above, there is a group of outliers that do not follow the same linear relationship.
     These stars fall along the bottom of the X-axis. (See Notebook called 'StarFitting' in my WorkArea to see the plot.
- One possible reason for the dispersion could be the result of a few outliers in the data. I created a histogram of the difference between the two G-K color values. When the difference is 0, the star matches to the correct template. In the histogram, the dominating bins correspond to 0 and 0.2. (0.2 represents one template away from correct template). Every other bin in the histogram is much smaller and almost impossible to see. Next step will be to build a density or heat map of points to see if the correct linear relationship dominates.  


### May 31m Thursday 
##### Isabelle
Kevin came yesterday (May, 30 Wednesday) afternoon to make the paperwork with Susan Lehr and to make  start the  contract  Today (May 31 Thursday).

Set up the environment and material conditions for Kevin:
- Went to MaryAnn  to have a key for Kevin for the computer Lab
- Ask Mark Wolfire for having more computer memory for Kevin (we could not copy the Gaia dr2 file with the amount of memory he had). Mark gave all the memory available locally on the blackstone computer in LMA computer lab, meaning that Kevin has to *git clone locally all the Gaia Github site on the Blackstone computer*.

Set up the environment for the follow-up of the project on the Gaia Github site
- "Summer Work" Wiki page
- "Summer" project page with 3 columns of tasks (todo, in progress, done)

Extinction work
- clean the python notebook that produce the extinction dictionary
- produce an extinction dictionary for the Gaia Bands (G2 used to produce values in the DR2 GAIA catalog)
- write the dictionary in a file
##### Kevin  
- Successfully cloned a new GitHub Repo on to local Blackstone machine. I now have much more disk space.  
- I was able to use Roxana's Template Functions after realizing that I was inputting the wrong variable in initially. 
- Began to work on adding a feature to the template function that provides the user to manually select what bands are used in the creation of the template.   

