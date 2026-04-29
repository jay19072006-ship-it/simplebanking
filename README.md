# simplebanking
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100

// Global variables
float balance = 0;
int pin = 1234;   // default PIN
char history[MAX][100];
int count = 0;

// Function to load data from file
void loadData() {
    FILE *fp = fopen("account.txt", "r");
    if (fp != NULL) {
        fscanf(fp, "%f", &balance);
        fclose(fp);
    }
}

// Function to save data to file
void saveData() {
    FILE *fp = fopen("account.txt", "w");
    if (fp != NULL) {
        fprintf(fp, "%f", balance);
        fclose(fp);
    }
}

// Deposit function
void deposit() {
    float amt;
    printf("Enter amount to deposit: ");
    scanf("%f", &amt);

    if (amt > 0) {
        balance += amt;
        sprintf(history[count++], "Deposited: %.2f", amt);
        printf("Amount deposited successfully!\n");
    } else {
        printf("Invalid amount!\n");
    }
}

// Withdraw function
void withdraw() {
    float amt;
    printf("Enter amount to withdraw: ");
    scanf("%f", &amt);

    if (amt > balance) {
        printf("Insufficient balance!\n");
    } else {
        balance -= amt;
        sprintf(history[count++], "Withdrawn: %.2f", amt);
        printf("Amount withdrawn successfully!\n");
    }
}

// Display balance
void checkBalance() {
    printf("Current Balance: %.2f\n", balance);
}

// Show transaction history
void showHistory() {
    printf("\nTransaction History:\n");
    for (int i = 0; i < count; i++) {
        printf("%d. %s\n", i + 1, history[i]);
    }
}

// PIN verification
int verifyPIN() {
    int entered;
    printf("Enter PIN: ");
    scanf("%d", &entered);

    if (entered == pin)
        return 1;
    else {
        printf("Incorrect PIN!\n");
        return 0;
    }
}

// Main function
int main() {
    int choice;

    loadData();

    if (!verifyPIN()) {
        return 0;
    }

    do {
        printf("\n--- Bank Account Simulator ---\n");
        printf("1. Deposit\n");
        printf("2. Withdraw\n");
        printf("3. Check Balance\n");
        printf("4. Transaction History\n");
        printf("5. Save & Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: deposit(); break;
            case 2: withdraw(); break;
            case 3: checkBalance(); break;
            case 4: showHistory(); break;
            case 5: saveData();
                    printf("Data saved. Exiting...\n");
                    break;
            default: printf("Invalid choice!\n");
        }
    } while (choice != 5);

    return 0;
}
