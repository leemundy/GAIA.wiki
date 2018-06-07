###  Follow up of the 2018 GAIA extinction summer project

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

