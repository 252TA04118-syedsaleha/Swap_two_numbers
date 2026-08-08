#include <stdio.h>

/* Function using temporary variable */
void swapUsingTemp(int *a, int *b) {
    int temp;

    temp = *a;
    *a = *b;
    *b = temp;
}


/* Function using arithmetic operators */
void swapUsingArithmetic(int *a, int *b) {
    *a = *a + *b;
    *b = *a - *b;
    *a = *a - *b;
}


/* Function using multiplication and division */
void swapUsingMultiplication(int *a, int *b) {

    if (*a == 0 || *b == 0) {
        printf("\nMultiplication method cannot be used when a number is zero.\n");
        return;
    }

    *a = (*a) * (*b);
    *b = (*a) / (*b);
    *a = (*a) / (*b);
}


/* Function using XOR */
void swapUsingXOR(int *a, int *b) {

    if (a == b) {
        return;
    }

    *a = *a ^ *b;
    *b = *a ^ *b;
    *a = *a ^ *b;
}


/* Display numbers */
void displayNumbers(int a, int b) {

    printf("\n----------------------------------\n");
    printf("First Number  : %d\n", a);
    printf("Second Number : %d\n", b);
    printf("----------------------------------\n");
}


/* Main function */
int main() {

    int num1, num2;
    int choice;

    printf("============================================\n");
    printf("          SWAPPING TWO NUMBERS\n");
    printf("============================================\n");

    printf("\nEnter the first number: ");
    scanf("%d", &num1);

    printf("Enter the second number: ");
    scanf("%d", &num2);

    printf("\n========== BEFORE SWAPPING ==========\n");
    displayNumbers(num1, num2);

    do {

        printf("\n============== MENU ==============\n");
        printf("1. Swap using Temporary Variable\n");
        printf("2. Swap using Arithmetic Operators\n");
        printf("3. Swap using Multiplication and Division\n");
        printf("4. Swap using XOR Operator\n");
        printf("5. Display Current Numbers\n");
        printf("6. Enter New Numbers\n");
        printf("7. Exit\n");
        printf("===================================\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

            case 1:

                printf("\nUsing Temporary Variable...\n");

                swapUsingTemp(&num1, &num2);

                printf("\nNumbers after swapping:\n");
                displayNumbers(num1, num2);

                break;


            case 2:

                printf("\nUsing Arithmetic Operators...\n");

                swapUsingArithmetic(&num1, &num2);

                printf("\nNumbers after swapping:\n");
                displayNumbers(num1, num2);

                break;


            case 3:

                printf("\nUsing Multiplication and Division...\n");

                swapUsingMultiplication(&num1, &num2);

                printf("\nNumbers after swapping:\n");
                displayNumbers(num1, num2);

                break;


            case 4:

                printf("\nUsing XOR Operator...\n");

                swapUsingXOR(&num1, &num2);

                printf("\nNumbers after swapping:\n");
                displayNumbers(num1, num2);

                break;


            case 5:

                printf("\n========== CURRENT VALUES ==========\n");

                displayNumbers(num1, num2);

                break;


            case 6:

                printf("\n========== ENTER NEW NUMBERS ==========\n");

                printf("Enter first number: ");
                scanf("%d", &num1);

                printf("Enter second number: ");
                scanf("%d", &num2);

                printf("\nNew numbers stored successfully!\n");

                displayNumbers(num1, num2);

                break;


            case 7:

                printf("\nThank you for using the Swapping Program!\n");
                break;


            default:

                printf("\nInvalid choice!\n");
                printf("Please enter a number between 1 and 7.\n");
        }

    } while (choice != 7);

    return 0;
}
