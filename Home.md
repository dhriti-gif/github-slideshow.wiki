Welcome to the github-slideshow wiki
/*Example 2: Program to calculate Circumference of a circle*/
#include <stdio.h>
#define Pl 3.14
int main( ) 
- { 
float radius, circumference;
printf("\nEnter the value of radius: ");
scanf("%f",&radius);
circumference = 2 * Pl * radius; 
printf("\nCircumference of circle with radius %f if %f \n \n", radius, circumference);
return 0; 
}
/*End of program */