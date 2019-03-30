_This is the blog post for the final assignment of the IBM Data Science Professional specialization by Coursera_

An algorithm for clustering neighborhoods in one city based on its venues, as we saw in a previous assignment, can be extended to more than one city, as to show the similarities between neighborhoods in any pair of cities. 
This can be a powerful tool for human resources departments when facing relocation of their employees worldwide, since they could show visually to their employees how their favorite neighborhoods are similar to other areas in the city of destination. In this way, HR can mitigate the uncertainty of what employees will find in the new location.

We have created a flexible algorithm using the Geonames database for neighborhood coordinates data and put it to work with two cities: Darmstadt (Germany) and Santiago (Chile). The results in this instance have not been as useful as expected, since the data for the city of destination was not precise enough for 
Even though the clustering seems like a good idea for this purpose, the data needed is still the most relevant piece on this puzzle and further research should be done to guarantee the best results.

After checking the results, we can say that the grouping has been disappointing, especially concerning city of destination. All the target postal areas have been grouped in the same cluster, something not specific enough to make a well informed decision to relocate somewhere else.
Further analysis shows that the reason for this is the lack of data on this city, that is, the ratio of available entries from the city of origin to the city of destination favors the former, which produces the following effect: neighborhoods in the first city are interestingly grouped, but in the second one, they are not.
It seems like this is a consequence an algorithm that is flexible enough to include almost any city (as long as it´s included in the Geonames database), at the cost of not being too specific if the data in that database does not go too deep in the areas of the city.
When running the algorithm using other pair of cities of which we find similar amount of data in the Geonames site, the areas of both cities seemed to be more relevantly grouped.
