## HackerRank - Progress (sql)

### 🗄️Problem Statement
Given an OCCUPATIONS table containing names and professions, generate two result sets:

#### Part 1: Display all names alphabetically, followed by the first letter of their occupation in parentheses.

Example: Priya(S)

#### Part 2: Count the number of people in each occupation and display the results in ascending order of count. If counts are equal, sort occupations alphabetically.

Required format: There are a total of 2 doctors.


SELECT CONCAT(Name ,'(', LEFT(Occupation, 1),')' ) 
  FROM Occupations
  ORDER by Name ASC ;
 
SELECT CONCAT('There are a total of ', COUNT(*),' ', LOWER(Occupation),'s.')
  FROM Occupations 
  GROUP BY Occupation 
  ORDER BY COUNT(*), Occupation ;
