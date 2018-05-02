### Time Record
Enter the rough hours on each week that you worked. You can record them each time that you work in a week and do the sum at the end of the week or first of the next week.

Sept 11 - 15
3

Sept 18 - 22 

5 hours

Sept 25 - 29
Total Week hours: 6

October 2 - 6  
_Monday (10/2):_ 1.5 hours 
_Tuesday (10/3):_ 1 hour 
_Wednesday (10/4)_: 2 hours
_Friday (10/6)_: 3 hours 
  
October 9 - 13
_Tuesday (10/10):_ 1 hour
_Wednesday (10/04):_ 2 hours
_Friday (10/13):_ 3 hours  

November 6 - 10  
_Tuesday_ 1 hour  
_Wednesday_ 2 hours  
Friday_ 3 hours

November 13 - 17  
_Monday_ 4 hours  
_Wednesday_ 2 hours
_Friday_ 3 hours

Jan 29 - Feb 2  
_Monday_ 3 hours
_Wednesday_ 2 hours
_Friday_ 3 hours

Feb 5th - 9th  
_Monday_ 3 hours
_Wednesday_ 2.5 hours
_Thursday_ 2 hours
_Friday_ 3 hours

Feb 12th - 16th
_Monday_ 3 hours  
_Wednesday_ 2 hours
_Thursday_ 3 hours
_Friday_ 3.5 hours

Feb 19th - 23rd  
_Monday_ 3 hours  
_Wednesday_ 2 hours  
_Thursday_ 3 hours  
_Friday_ 3 hours  

Feb 26th - Mar 2nd  
_Monday_ 3 hours
_Wednesday_ 2 hours

Mar 5th - Mar 10th  
_Monday_ 2 hours  
_Wednesday_ 2 hours  
_Thursday_ 4 hours  
_Friday_ 3 hours  

Mar 12th - Mar Mar 17th  
_Monday_  3 hours  
_Wednesday_ 2 hours  

Mar 26th - Mar 30th  
_Monday_ 3 hours  
_Wednesday_ 2 hours  
_Friday_ 3 hours  

April 2nd - April 6th  
_Monday_ 3 hours 
_Wednesday_ 2 hours  
_Friday_ 4 hours  
_Saturday_ 3 hours  

April 8th - April 13th  
_Monday_ 3 hours

April 23rd - April 27th  
_Monday_ 3 hours  
_Wednesday_  2 hours  
_Friday_ 3 hours

April 30th - May 3rd  
_Monday_ 3 hours  
_Wednesday_ 2 hours  

........

........

### Work log
Enter information about what you are working on and what you have completed. This can be sentences to remind you and us where you are. If you have questions that you need answered, you can use this as a reminder board. Be brief. Use paragraphs to separate ideas or accomplishments. Please make entries from the "top down" so that the latest entry is closest to this explanation. 

May 2nd  
I began to rework on the cloud model. Initially, I spaced out the distance of each star linearly. This was always a rough model and not correct. Today, I used a function provided by Isabelle to create a better distance model. I was a little confused initially towards how to use it, but I ended up conceptually understanding. I am still working on finalizing the model.  

April 27th  
I continued to work with Asynchronous queries with DR2. I spent time deciding how I would split up the region containing Rho Ophiucius because the entire region would contain too many stars. The query can only fill up 3 million rows, and Oph will go beyond that. I decided to split up the region into 9 squares, where each square is 3 x 4.33 degrees. I also ran into a problem during the last hour of work because the University Wi-Fi kept crashing. This stopped me from running further scripts. 

April 9th  
I determined that my method of creating theoretical clouds using a 4D nearest neighbor was not producing the results I actually wanted. There does not seem to be a significant difference between different levels of extinction. I am currently rewriting the code to remove any extincted stars with an observed G mag greater than 20. I am still working on the code at the moment.

April 6th  
I began to create imaginary clouds over a random distribution of stars between (0,10) on the x and y axis. I used a X-matched catalog of GAIA and 2MASS, and assigned a random star from the star to one of the (X,Y) coordinates. With these stars plotted, I created three different circles that will act as hypothetical clouds. I wrote a similar code to StarSelection where the function would find all stars located inside of each circle. This allowed me to add a unique magnitude of extinction to all stars in each cloud. I finished the day working on writing a function that calculates the extinction coefficients for the G, K, and J bands. I ran into a little trouble getting accurate results.  

April 7th  
I continued to work on the extinction function, and I eventually got it to output correctly. I tested the function by making relative SEDs for the stars in each hypothetical cloud and all stars outside the clouds. As I adding different magnitudes of extinction to each cloud, I received SEDs similar to the ones I made for CHAMII. I also calculated nearest neighbors and a distant map using different extinction values, and I noticed the clouds being formed as the extinction was increased. 

April 4th  
Today, I continued to work on creating the 3d data cube. I am attempting to work on a practice example with a small number of test points in 3d space. I will then calculate the nearest neighbor values for those test points. I ran into some conceptual trouble on how to attain this. I was running into issues with the 3d arrays being used to calculate nearest neighbor values. 

April 2nd  
I investigated the strip of data that appears to be missing from my region of CHAM II. I determined that the line only appears in my data when I remove all GAIA duplicate sources. None of the other data filtering causes the line to appear. To check this further, I returned to my catalogue of just data from GAIA and found the same results. There might just be a problem with the region I am working in. I also began work on creating a 3D cube of data, similar to what Ryan is doing. I will continue this work on Wednesday.

March 30th  
I continued to make SED plots of various stars within CHAMII and CHAMIII. I made a few plots with stars located in a single cloud. Each SED was colored to match which contour it belonged to. These plots did not show any indication of extinction increasing as you went to higher contour levels. However, it was not really possible to tell because the number of stars was quite low. I also compared more SED plots of stars within the clouds and stars outside the clouds. Upon testing variuos regions of stars outside the cloud, I noticed a solid trend where the SEDs from stars outside the cloud matched the templates from last semester better. Longer wavelengths reached ~3 mag. The SEDs from stars within the clouds were almost always shifted to >5 mag or higher. There were a few cases where the SED for a star within a cloud matched the SEDs of stars outside the clouds; I believed that it was possible for these stars to be in front of CHAMII/III. Unfortunately, without the parallax measurement, it is impossible to determine. 

March 28th  
Today, I created a loglog scatter plot of the distance in parsecs vs the nearest neighbor distance for all stars that had a parallax value. Unfortunately, only 28 stars in my field have parallax, so the plot did not reveal too much. There was a slight increase in nearest neighbor distance around the the distance CHAMII/III is from Earth. However, it was only one star that provided this bump. I also created SEDs for all stars located in the same contour level at different parts of the cloud and stars located outside of both clouds. I plotted these SEDs onto the same figure and noticed a nice trend. All stars located within the clouds were noticeably shifted compared to stars outside of the clouds. This immediately indicates extinction is effecting these stars. 

March 26th  
I corrected my notebook to create individual SEDs. Last time, I was averaging up magnitudes across all stars within a contour region. I was confused with what I needed to do. After correcting my code, I began outputting SED plots of stars within the contours of CHAM II and III. There already appears to be some extinction present in these stars. I also began to work on a plot that has all stars with a known parallax. The X axis will contain the parallax, and the y axis will contain the distance to the 1st, 5th, and 30th nearest neighbor. Both axes will be in a log10 scale.

March 14th  
Today, I worked on creating Relative SEDs for stars within the contours of CHAMII and CHAMIII. I ran into a lot of errors when I adapted the code from last semester to work with the output of the StarSelection function. There also appears to not be too many stars with a Gmag < 17.0 within higher contours of the cloud. The final SEDs I received do not seem to be completely correct, I will have to continue to work on the script to ensure accurate SEDs. 

March 12th  
I began to work on creating SEDs from stars located within contours in the CHAMII and CHAMIII clouds. I began by crossmatching the region with 2MASS. At first, I used 5 arcseconds in the cross match. After removing any duplicate sources, I ran the data through the distance map function. There was an obvious line of stars that were removed. I believe this ma have been caused by the original 5 arcsecond radius. I switched the radius to 2 arcseconds, and the final distance map appears to not have this horizontal line of missing stars. The last thing I did was edit the StarSelection function to append all magnitude values from GAIA and 2MASS into the final selected star matrix. Now, the function finds all stars located in certain contours, and it provides the magnitudes for all of the stars. The next step is to create SEDs from those magnitudes.   

March 9th  
Today, I continued to work out any kinks from StarSelection. I found a problem with the function where if you tried to find stars in the highest level contour, it would fail. I was able to fix this issue completely, so you can now search through any contours without the fear of it breaking. Overall, I am confident that the function is complete; I did not find any other bugs during today's session. The last thing I did today was verify the distance map created by the distance_map function matched with the extinction plot on DS9. At first, the two maps did not agree, but I soon realized that I was using an out of data version of the distance_map function. I also realized that the region I selected cut off the bottom of CHAMII, so I collected a new region of data. I am confident that the distance_map matches with the extinction map. 

March 8th  
Today, I spent a lot of time testing StarSelection. I figured it would be easier to see whether it is finding the correct amount of stars in each contour if the image was zoomed in on the contour in question. With this in mind, I edited the function to display an adjacent contour plot that zooms in on the chosen contour. The function will only add on this adjacent image if you specify an RA and DEC. With the zoomed in plot, I was able to easily count how many red stars were inside of the contour. After testing out a couple different contours, I counted the same number of stars that the function reported in the output. I also added a feature that allows the user to specify what the max G mag value of all the stars can be. It is also an optional parameter, so the stars/data do not have to be reduced by their G mag valus.

March 5th  
I spent majority of the time working with Roxana to incorporate her distance_map function with StarSelection. Overall, everything appears to be working as planned. I also spent a good amount of time adding comments to my function, so you can understand what each part does. I still need to add more comments and perform a few tests on starselection. 

Feb 28th  
Today, I made improvements to the StarSelection function. In the original script, if there was a contour contained within another contour, the contours would become mixed together. If I wanted to only select stars from the lower level contour, the original function would select all stars contained within the lower and higher contour. This would result with more stars selected than desired. With the update, If I focus on the lower contour, the code will ignore the higher contour completely, so no extra stars will be added. I also added one last update to the function which removed the N parameter. (Defined how big the grid was). I realized that this parameter was redundant, so now there is one less variable and it is easier to use. The next update I plan to work on is making the parameter for an RA and DEC to become optional. This will allow the code to select all stars located in a certain contour level. 

Feb 26th  
Today, I compared my distanceMap function with Roxana, and we determined that her code runs about ~5-6 seconds faster. I do not believe that is a radical difference, and it shows that both of our codes run pretty efficiently. I also was able to convert the distanceMap function and StarSelection function into one jupyter script. I ran into several bugs when redefining the function due to unforeseen errors, but I was able to remove them. The code published to Github uses CHAMII and CHAMIII as an example. You can test out another region by simply changing the data you input at the very beginning. That version also requires the user to input an RA and DEC value to select a contour. In the future, I will make that argument optional. 

Feb 23rd  
I continued my work regarding the selection of stars within certain contour lines. I believe that I discovered a few of the bugs that were causing me trouble yesterday. I am more confident that the code finds every star within a given contour. Once I reached that point, I converted my code into a function called 'StarSelection'. It takes 4 arguments: the distance Array, RA value, DEC value, and contour level. The RA and DEC values is a single point lying within a contour line. The function works almost perfectly. If a contour line is not closed, then more stars are chosen than it should. 
Feb 22nd  
I continued to experiment with the method mentioned in last entry. I managed to understand the different aspects of the function and had solid progress. Using for loops, I am able to select stars within certain contour values by simply specifying a region on the contour plot based on RA and DEC. The code will only select stars within a contour that I choose. It appears to work most of the time, however bugs are still present. There are times where it will select stars outside of the chosen contour, and sometimes it will not select all of the stars lying within the chosen contour. 

Feb 21st  
Today, I focused on extracting stars within the lines of the contours. I ran into a roadblock early on when I tried to plot the data onto the contour plot. I discovered that the scales between the two plots were much different, so the stars were hidden on the contour plot. I ended up fixing this issue by reading the manuals within matplotlib, so I can know plot the stars on top of the contours. I also made progress towards extracting data within contour lines. I discovered a function within pyplot that allows you to extract the X and Y coordinate values from within every contour line plotted. I am still experimenting with it to understand it better. I believe this may provide an excellent way to extract stars from specific contour lines. 

Feb 19th  
Today, I attempted to perform KDTree nearest neighbor calculations in three dimensions. I ran into a problem with the coordinate system. The distance (or z axis) measurements skewed my results by a significant margin. Almost every data point had the exact same nearest neighbor value. In order to correct this issue, I will have to convert each data point to the correct axis, and I may normalize each axis to try as an example. I believe on Wednesday I will switch my focus towards selecting stars within contour lines. 

Feb 9th  
I was able to create my first distance map from a random set of data. I spent some time experimenting with the script with different K values. The biggest issue with my script is the run time. If I try to run it was the data from NGC 2264, the script will take roughly 1 hour to run. I realized that I did not need a grid with 100x100 pixels, so I reduced it to 15x15. This reduced the run time by a large factor. It allowed me to run the script using the real data in about ~1.5 minutes. That is still longer than I would like. The image that it displays is also hard to look at and see any noticeable cloud features. I will continue to work on this code over the weekend. 

Feb 8th  
I continued my work for the distance map. I spent majority of the time figuring out how to manipulate the arrays that contain the (x,y) values for the grid that I created. Once I understand the dimensions of the arrays and how to use them, I incorporated the KDTree nearest neighbor algorithm. I first ran the code only using the first row of pixels on my grid. I appeared to work due to the fact that any random points close to the first row had darker colors representing a smaller distance to its nearest neighbor. 

Feb 7th  
I made great progress on the construction of the distance map. I finally understand a strategy to construct one. I am initially working with 20 randomly selected points to act as stars, and I created a 100x100 grid (I may make it smaller in the near future for tests). I will iterate over each "pixel" from the grid and compute its nearest neighbor using a KDTree method. This will allow me to assign a specific distance to that pixel. I had trouble figuring out a method to iterate over each pixel on the gird due to the complexities of the matrix created from the 100x100 grid, but I ended up finding a way to do this. Now, I simply have to write the code that assigns each pixel a distance value, from there the distance map will be complete. I hope to have significant progress on this work by Friday

Feb 5th  
In today's meeting, I worked with both Ryan and Roxana regarding different strategies to create the contours on the distance map. I chose to pursue the method of creating a meshgrid and figuring out a way to connect the np.meshgrid function with the nearest neighbor distance values. I am running into trouble because to create a contour plot over the meshgrid, I require a function Z using the X and Y arrays. 

Jan 30th  
I continued reading through various documentation regarding the K Nearest Neighbor algorithm. I wrote a code that placed test points on a general x and y plot. Then, I randomly chose a few other points on the plot and had KNN decide which region on the plot the new points belonged to. It was successful, but this required the use of classifying all points on the plot. This would not be the strategy to pursue when dealing with large quantities of stars. It did provide a strong example about what the KNN algorithm is. I am now reading through Sci Kit Learning tools regarding the KNN algorithm. 

Jan 29th  
For today, I reacquainted myself with the linux system and Jupyter notebook. I also downloaded data from the DR1 catalogue focused on the part of the sky containing NGC 2264. I ran into a little trouble because I initially forgot how to correctly query the data on Vizier. I ended up receiving ~7300 stars. With these stars, I will be able to create a distance map. I spent majority of the day reading on the algorithms that enable you to be able to do this. 

November 17th 2017  
Today, I ran through my code that separates each by their temperature (Teff) value. I realized that there was a bug in my script because I found that the total number of stars between every temperature exceeded 20000. It was near ~49000. This implies that the filter for just class V stars was not working properly. I was unable to figure out the error in my code, but will be investigating it and should fix it by our Tuesday meeting. I also plotted the 2 sets of templates with their error in each band, one for Temp subgroups and one for color subgroups. The templates corresponding to the color subgroups showed noticeably smaller error bars. One apparent detail for the color subgroup templates is that the cooler stars have much bigger error bars. This appears to be the cause due to how the blackbody curve acts for cooler stars compared to hotter stars.  
I also began to work on comparing templates between class V stars and the giant branch in the HR diagram. My goal is to compare the two templates and determine how much they are different from each other. 

November 15th 2017  
I compared the dispersion between the two sets of SED templates. The two sets were subgroups of Temperature and Color (G-K). The dispersion was calculated by comparing the standard deviation of the standard deviation for each Band in all templates. I determined that there did not appear to be a huge difference in the dispersion for the two template groups. After that, I made a third group of templates by splitting the temperatures up into a unique array of all measured temperatures in our catalog. As a result, I was given 38 different unique temperatures for class V stars. I made sure that the temperatures still fell within 4000-10500K. The jupyter cell requires a long time to run, so I will work on making it more efficient/easier to use. 

November 8th 2017  
I figured out how to make a normalized histogram in Python. I did not realize that there was a built in parameter for plt.hist. After I fixed that, I continued to look for the systematic problem/error in my X^2 code. I believe I found the issue. The problem was that I was inputting the incorrect theoretical color value for each template. I was inserting the same value, which happened to be B, into the theory. This explains why stars near the bottom right of HR diagram exhibited greater X^2 values than those at the top left. 

November 1st 2017  
I added the distance in parsecs to all of the stars that fell within the two regions of G-J. I also added the third table of stars that fell below the theoretical line in blue. I noticed that many of the stars were greater than roughly 100-130 parsecs away. I made a second HR-diagram plot that filtered any stars greater than 100 parsecs. The resulting plot appeared to be thinner along the main sequence. 

October 27th 2017  
I continued my work using the HR-diagram and simbad. I realized that my original filter for G-J values included stars that were right at the bottom line of the main sequence. The goal was to find stars that were well above that line to figure out what is causing the main sequence to be as wide as it is. I corrected this issue by simply decreasing the G and G-J values that stars could be. After I made the change, I finished the list of 20 stars in each zone. I found some interesting stars that I will need to think more about. The last thing I need to do is filter out stars below the main sequence line. I am currently trying to figure out how to find those stars without taking any stars above the line. 

October 26th 2017  
I made a lot of progress on my individual assignment. I began by investigating the group of stars in the G-J region of 0.0 to 0.5 range. After having python print out their RAs and DECs, I searched each star on the simbad catalog. Early on, I noticed a star that was classified as a IV star. I realized that my script was not properly filtering out non class V completely. The number of sources dropped by around ~1500. Once that issue was fixed, I continued the research in simbad. I noticed that several stars did not have any Radial Velocities recorded. There were also two stars that were inside of the the open star cluster, Cl Melotte 20 and had radial velocities/Proper motion listed. I also noticed that I did not update my hours for last week, I will make sure that I update that tomorrow during the lab session. 

October 20th 2017  
I was able to find the bug in my script that caused my plots to look very strange. I was not taking into account the mask values in the arrays. When I would go to take an average, it would yield 'nan'. I was able to correct this issue by writing if statements that filter for only non masked values. Once my plots were fixed, I worked on placing all of these Magnitude values into 2d arrays. I was able to store both the absolute and relative mag values into their own separate 2d arrays. It took a little trial and error to fully understand how to use the arrays. Now, I can plot the SED models much quicker and easier. Next, I will begin the X^2 analysis.

October 18th 2017  
I had to alter my filter for the class V stars. I had too many stars fitting into the category of class V (~45000 sources). I altered the filter and trimmed the number down to ~22000. After I made this correction, the script that seperates each star into a specific temperature could not find any stars between 5000-5500K. I knew this could not be correct. I was able to adjust my code to be able to find the stars between 5000-5500K, but something unusual happened to my SED plots. It would only plot two data points, the average Bmag and average Vmag. For other plots, it only would plot one Absolute Magnitude value at 0.0 Effective Wavelength. There must be an obvious bug in my script, once I find it, The SED plots should be done, and I can begin the Chi squared analysis.

October 13th 2017  
I began by finalizing the script that placed each star into a separate temperature range (+-500). I was also able to filter out all stars that were not luminosity class V. With these two components done, I worked on creating the Absolute magnitude SED. I attempted to create one long cell that performed the two previous steps (Temp ranges, and class V stars), but I ran into bugs and the code took a long time to run. I plan to separate these cells to alleviate the run time and possibly remove any unexpected bugs. Once that is complete, the SED can be created. 

October 6th 2017  
I began creating plots such as Gmag vs Jmag, Gmag vs J-G, etc and noticed I still had several outliers/duplicates in my plots. I initially masked the x and y arrays in the plots to manually remove the duplicates, but that did not fully solve the problem. I read through the code about how to remove duplicates by masking entire rows in a table. After removing these duplicate sources, I created a few plots and noticed a great improvement without the need for any further masking.  
  
October 4th 2017
I had trouble figuring out how to mask each magnitude value against the Qfl array (AAA). I discovered that I had a syntax error when assigning boolean values to the masked array. Once I was able to finish the masking, I created several color-magnitude diagrams and the error in magnitude vs the magnitude.   

October 2nd 2017
I worked remotely from my personal computer. I continued my effort to figure out how to mask the magnitude(J/G/K) array values with the Flag(AAA) values. I was unable to accomplish this goal, I plan to discuss this for Tuesday's (10/3) meeting. I also noticed that I must not have saved my edit to this wiki page last Friday (10/29) because I did not update my work log. I corrected this issue. 

September 29th 2017
I corrected the issue with the copied arrays to ensure my code works the same each time. I also investigated how to mask an array to account for the Flag values(AAA). I attempted multiple strategies, I was unable to get them to work. 

September 27th 2017
I had issues with my Git tree. I had files that were not up to date with the Git repository, so I was unable to execute "git pull". I was able to resolve the issue by using "git commit -a", and following up with a git push to update my local repository. I cross matched with 2Mass and created some histograms for the apparent/absolute magnitude in G/K/J band. I also created a distance vs error in the distance plot. I need to give that plot another look because I do not believe I found the error in distance correctly. I also need to create color-color plots.

September 22nd 2017
I received help and was able to resolve the issue with the .vot files. This allowed me to progress through the lab work. I made several plots and histograms, and answered the questions brought up in the packet.

September 20th 2017
I had trouble downloading the correct file types from Vizier. I thought I downloaded .vot files, but they were actually .html files. I was unable to read the files into jupyter notebook due to the error in downloading. 



