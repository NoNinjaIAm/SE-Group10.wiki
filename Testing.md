# Testing Methods
During this testing phase of the FRUHB website, the team is using a combination of Pytest, w3af, and selenium to perform tests. Pytest will be used to unit test backend functions and to unit test functions that are used by the database. W3af and selenium will be used to pen test the front-end features of the website. Also, the team is following a semi-linear workflow model where there are hard objectives set every week with occasional backtracking to improve features as test cases are written. The team has adopted the waterfall test methodology as it provides a fluid yet linear set of objectives. 

Software Used:
- W3af – security and compliance testing 
- Selenium – web testing 
- PyTest – unit testing 

## Database Function Testing
For testing the database helper functions, we used Pytest. 3 of the 18 test functions we wrote were designed to fail while the rest pass. This Pytest file is primarily designed to test for errors in logic.

test_sql_functions.py located in the Backend branch:
![image](https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/24b7764b-023d-4165-82f5-40cbec14c9cd)
![image](https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/aa6165ee-9c1c-485e-8185-fd90efb86c25)


