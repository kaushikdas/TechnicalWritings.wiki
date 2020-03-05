### Why Pig?
* Relieves from cumbersome process of writing mappers and reducers
* Provides scripting language Pig Latin to write SQL-like code to do map reduce job
* UDFs (user defined function) make it highly extensible

### Where does Pig sit?

```
+----------------------------+
|            Pig             |
+----------------+-----------+
|    MapReduce   |    TEZ    |  <---- underlying map reduce engine
+----------------+-----------+
|           YARN             |
+----------------------------+
|           HDFS             |
+----------------------------+
```
### Activity
> Find old 5-star movies

```pig
/**
 * Create a _relation_ named ratings by loading file u.data file from
 * *HDFS*. Pig by default expects the file to be TAB delimited and
 * this file is already TAB delimited.
 * The relation is created with the schema that is specified during
 * reading the file from HDFS and by assigning name and type to each
 * field as specified by the schema description.
 **/
ratings = LOAD '/user/maria_dev/ml-100k/u.data' AS
              (userID:int, movieID:int, rating:int, ratingTime:int);

metaData = LOAD 'user/maria_dev/ml-100k/u.item'
    USING PigStorage('|') -- because this file uses | as delim
    AS (movieID:int, movieTitle:chararray, releaseDate:chararray,
        videoRelease:chararray, imdbLink:chararray);

nameLookup = FOREACH metaData GENERATE movieID, movieTitle,
        ToUnixTime(ToDate(releaseDate, 'dd-MMM-yyyy')) AS releaseTime;

ratingsByMovie = GROUP ratings BY movieID;
avgRatings = FOREACH ratingsByMovie GENERATE group as movieID, AVG(ratings.rating) as avgRating;
fiveStarMovies = FILTER avgRatings BY avgRating > 4.0;
fiveStarsWithData = JOIN fiveStarMovies BY movieID, nameLookup BY movieID;
oldestFiveStarMovies = ORDER fiveStarsWithData BY nameLookup::releaseTime;
DUMP oldestFiveStarMovies;
```
  
### Good Tutorials
1. https://www.cloudera.com/tutorials/beginners-guide-to-apache-pig/.html
2. https://www.cloudera.com/tutorials/how-to-process-data-with-apache-pig.html