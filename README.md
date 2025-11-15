# Foods-products-according-to-grading-criteria
Design a C Program to assign Grades for Food Products according to their Quality.

#include <stdio.h>

int main() 

{

 char grade;
 
 printf("Enter the grade of the food product (A/B/C/D): ");   
 
 scanf(" %c", &grade);

      if (grade == 'A')
{

printf("Grade A: Premium quality\n");

}

else if (grade == 'B')

{

printf("Grade B: Standard quality\n")

else if (grade == 'C')
 
{

printf("Grade C: Acceptable quality\n");

}

else if (grade == 'D')

{

printf("Grade D: Rejected\n");

}

else {

printf("Invalid grade entered. Please enter A, B, C, or D.\n");

}

return 0;

}
