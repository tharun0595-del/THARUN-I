#include <stdio.h>

#include <stdlib.h>

void showMenu(void)

{

printf("\n===== CALCULATOR =====\n");

printf("1. Add\n2. Subtract\n3. Multiply\n4. Divide\n");

printf("5. Remainder (whole numbers)\n6. Exit\n");

printf("Enter your choice: ");

}

/* Throw away the rest of the typed line */

void clearInput(void)

{

int c;

while ((c = getchar()) != '\n' && c != EOF)

;

}

/* Keep asking until a number is typed */

double readNumber(const char *message)

{

double value;

int status;

printf("%s", message);

while ((status = scanf("%lf", &value)) != 1) {

if (status == EOF)

exit(0);

clearInput();

printf("Not a number. Try again: ");

}

return value;

}

int main(void)

{

int choice, status;

double a, b;

do {

showMenu();

status = scanf("%d", &choice);

if (status == EOF)

break;

if (status != 1) {

clearInput();

choice = 0; /* treated as invalid */

}

if (choice == 6)

break;

if (choice < 1 || choice > 6) {

printf("Invalid choice.\n");

continue;

}

a = readNumber("Enter first number : ");

b = readNumber("Enter second number: ");

switch (choice) {

case 1: printf("Result = %.2f\n", a + b); break;

case 2: printf("Result = %.2f\n", a - b); break;

case 3: printf("Result = %.2f\n", a * b); break;

case 4:

if (b == 0)

printf("Error: cannot divide by zero.\n");

else

printf("Result = %.2f\n", a / b);

break;

case 5:

/* % works only on integers; check the range before converting */

if (a < -1000000000 || a > 1000000000 ||

b < -1000000000 || b > 1000000000 ||

a != (long)a || b != (long)b)

printf("Error: enter whole numbers up to 1000000000.\n");

else if (b == 0)

printf("Error: cannot divide by zero.\n");

else

printf("Result = %ld\n", (long)a % (long)b);

break;

}

} while (1);

printf("Thank you.\n");

return 0;

}
