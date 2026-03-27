Skip to content
Lingeshwaran1728
ex5
Repository navigation
Code
Issues
Pull requests
Actions
Projects
Security
Insights
Owner avatar
ex5
Public
Lingeshwaran1728/ex5
Go to file
t
Name		
Lingeshwaran1728
Lingeshwaran1728
Update README.md
3d9f302
 · 
2 weeks ago
README.md
Update README.md
2 weeks ago
Repository files navigation
README
sorting-of-numbers
Aim
To write and execute an Assembly Language Program for sorting data in Ascending and descending order using 8051 microcontroller on Keil software.
Apparatus Required
Personal Computer
Keil µVision software
Algorithm(ASCENDING ORDER)
Initialize the register R7 with count (number of elements).
Get the first two elements into two registers.
Compare the two elements:
If the value in register R0 is lower, exchange A and R0 data.
Otherwise, increment pointer and decrement register R7.
Check if R7 = 0 → if yes, move the register R0 & A.
Increment pointer and decrement R7.
If R7 ≠ 0, repeat from Step 2.
Otherwise, stop the program.
Program (Ascending order)
       MOV R7,30H     
       DEC R7         

LOOP1: MOV R0,#40H
       MOV R6,30H
       DEC R6

LOOP:  MOV A,@R0
       INC R0
       MOV B,@R0
       CJNE A,B,NEXT

NEXT:  JC DOWN

       MOV @R0,A
       DEC R0
       MOV @R0,B
       INC R0

DOWN:  DJNZ R6,LOOP
       DJNZ R7,LOOP1

HERE:  SJMP HERE

END

OUTPUT(Ascending order)
Entering the number of elements to be stored in 30H

image
Entering the elements in 40H

image image image
Algorithm(Descending order)
Initialize the register R7 with count.
Get first two elements in two registers.
Compare the two elements of data:
If the value of R0 register is high, then exchange A and R0 data.
Else, increment pointer and decrement register R7.
Check if R7 = 0, then move the contents of R0 and A.
Again increment pointer and decrement R7.
Check if R7 = 0:
If No, repeat the process from Step 2.
If Yes, stop the program.
Program (Descending order)
LOOP1:MOV R0,#40H
MOV R6,#04h
DEC R6
LOOP:MOV A,@R0
INC R0
MOV B,@R0
CJNE A,B,NEXT
NEXT:JNC DOWN
MOV@R0,A
DEC R0
MOV@R0,B
INC R0
DOWN:DJNZ R6,LOOP
MOV R1,#04h
DJNZ R1,LOOP1
END











OUTPUT(Descending order)
image
RESULT:
Thus the sorting of given data was done using 8051 keil software.

About
No description, website, or topics provided.
Resources
 Readme
 Activity
Stars
 1 star
Watchers
 0 watching
Forks
 5 forks
Report repository
Releases
No releases published
Packages
No packages published
Contributors
1
@Lingeshwaran1728
Lingeshwaran1728
Footer
© 2026 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Community
Docs
Contact
Manage cookies
Do not share my personal information
