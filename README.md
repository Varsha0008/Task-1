#include <stdio.h>
#include <string.h>

struct Student {
    int roll;
    char name[50];
    int age;
    char phone[15];
    char email[50];

    int cultural;
    int sports;
    int technical;

    int total;
    float average;
    char grade;
};

/* Function to calculate result */
void calculateResult(struct Student *s) {
    s->total = s->cultural + s->sports + s->technical;
    s->average = s->total / 3.0;

    if (s->average >= 80)
        s->grade = 'A';
    else if (s->average >= 60)
        s->grade = 'B';
    else if (s->average >= 40)
        s->grade = 'C';
    else
        s->grade = 'F';
}

/* Function to search student */
void searchStudent(struct Student s[], int n, int roll) {
    int i;
    for (i = 0; i < n; i++) {
        if (s[i].roll == roll) {
            printf("\nStudent Found!\n");
            printf("Name: %s\n", s[i].name);
            printf("Total: %d\n", s[i].total);
            printf("Grade: %c\n", s[i].grade);
            return;
        }
    }
    printf("\nStudent not found.\n");
}

/* Function to display leaderboard */
void leaderboard(struct Student s[], int n) {
    int i, j;
    struct Student temp;

    for (i = 0; i < n - 1; i++) {
        for (j = i + 1; j < n; j++) {
            if (s[i].total < s[j].total) {
                temp = s[i];
                s[i] = s[j];
                s[j] = temp;
            }
        }
    }

    printf("\nLeaderboard:\n");
    printf("Name\tTotal\tGrade\n");
    for (i = 0; i < n; i++) {
        printf("%s\t%d\t%c\n", s[i].name, s[i].total, s[i].grade);
    }
}

int main() {
    int n, i, choice, roll;

    printf("Enter number of students: ");
    scanf("%d", &n);

    struct Student s[n];

    for (i = 0; i < n; i++) {
        s[i].roll = i + 1;

        printf("\nEnter details for Student %d\n", s[i].roll);

        printf("Name: ");
        scanf("%s", s[i].name);

        printf("Age: ");
        scanf("%d", &s[i].age);

        printf("Phone: ");
        scanf("%s", s[i].phone);

        printf("Email: ");
        scanf("%s", s[i].email);

        printf("Cultural marks: ");
        scanf("%d", &s[i].cultural);

        printf("Sports marks: ");
        scanf("%d", &s[i].sports);

        printf("Technical marks: ");
        scanf("%d", &s[i].technical);

        calculateResult(&s[i]);
    }

    do {
        printf("\nMENU\n");
        printf("1. Search Student\n");
        printf("2. Display Leaderboard\n");
        printf("3. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            printf("Enter roll number: ");
            scanf("%d", &roll);
            searchStudent(s, n, roll);
        } 
        else if (choice == 2) {
            leaderboard(s, n);
        }

    } while (choice != 3);

    return 0;
}
