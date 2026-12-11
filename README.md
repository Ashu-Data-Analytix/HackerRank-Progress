## HackerRank - Progress (sql)

### #001 Problem Statement 🗄️
Given an OCCUPATIONS table containing names and professions, generate two result sets:

#### Part 1 :  Names with Occupation Initials
Display all names alphabetically, followed by the first letter of their occupation in parentheses.<br> Example: Priya(S)

#### Part 2 :  Occupation Count
Count the number of people in each occupation and display the results in ascending order of count. If counts are equal, sort occupations alphabetically.<br> Required format: There are a total of 2 doctors.

---------------------------------------------------------------------------------
## My SQL Solutions 💻

#### Part 1 : Names with Occupation Initials

```SELECT CONCAT(Name ,'(', LEFT(Occupation, 1),')' )  FROM Occupations ORDER by Name ASC ; ``` 

#### Part 2 : Count of Each Occupation

``` SELECT CONCAT('There are a total of ', COUNT(*),' ', LOWER(Occupation),'s.')  FROM Occupations  GROUP BY Occupation  ORDER BY COUNT(*), Occupation ; ``` 

---------------------------------------------------------------------------------
SQL Concepts & Functions Used :-

SELECT – Retrieve data. <br> CONCAT() – Combine strings. <br> LEFT() – Extract the first character. <br> LOWER() – Convert text to lowercase. <br> COUNT() – Count records. <br> GROUP BY – Group occupations. <br> ORDER BY – Sort results.

### 📖Explanation

##### Part 1: <br> LEFT() extracts the first letter of the occupation. <br> CONCAT() combines the name and occupation initial. <br> ORDER BY Name ASC arranges names alphabetically.

##### Part 2: <br> COUNT(*) counts people in each occupation. <br> GROUP BY Occupation groups similar professions. <br> LOWER() converts occupation names to lowercase. <br> ORDER BY COUNT(*) ASC, Occupation ASC sorts by count and then alphabetically.

## Output 📊 
Aamina(D) <br> Ashley(P)  <br> Belvet(P)  <br> Britney(P)  <br> Christeen(S)  <br> Eve(A)  <br> Jane(S)  <br> Jennifer(A) <br> Samantha(A)  <br> There are a total of 3 doctors.  <br> There are a total of 4 actors.
______________________________________________________________________________
### #002 Problem Statement 🗄️

