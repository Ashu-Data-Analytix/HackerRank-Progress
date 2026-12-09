## HackerRank - Progress (sql)

### 🗄️Problem Statement
Given an OCCUPATIONS table containing names and professions, generate two result sets:

#### Part 1:  Names with Occupation Initials
Display all names alphabetically, followed by the first letter of their occupation in parentheses.

Example: Priya(S)

#### Part 2:  Occupation Count
Count the number of people in each occupation and display the results in ascending order of count. If counts are equal, sort occupations alphabetically.

Required format: There are a total of 2 doctors.

## 💻 My SQL Solution
##### Names with Occupation Initials

SELECT CONCAT(Name ,'(', LEFT(Occupation, 1),')' ) 
  FROM Occupations
  ORDER by Name ASC ;

##### Count of Each Occupation

SELECT CONCAT('There are a total of ', COUNT(*),' ', LOWER(Occupation),'s.')
  FROM Occupations 
  GROUP BY Occupation 
  ORDER BY COUNT(*), Occupation ;


### SQL Concepts & Functions Used :-
SELECT – Retrieve data.
CONCAT() – Combine strings.
LEFT() – Extract the first character.
LOWER() – Convert text to lowercase.
COUNT() – Count records.
GROUP BY – Group occupations.
ORDER BY – Sort results.

### 📖Explanation
##### Part 1:
LEFT() extracts the first letter of the occupation.
CONCAT() combines the name and occupation initial.
ORDER BY Name ASC arranges names alphabetically.

##### Part 2:
COUNT(*) counts people in each occupation.
GROUP BY Occupation groups similar professions.
LOWER() converts occupation names to lowercase.
ORDER BY COUNT(*) ASC, Occupation ASC sorts by count and then alphabetically.

## 📊Output
Aamina(D) 
Ashley(P) 
Belvet(P) 
Britney(P) 
Christeen(S) 
Eve(A) 
Jane(S) 
Jennifer(A) 
Samantha(A) 
There are a total of 3 doctors. 
There are a total of 4 actors.


