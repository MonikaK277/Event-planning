#include <stdio.h>
#include <string.h>

#define MAX_GUESTS 50
#define MAX_LEN 50

struct Event {
    char namex[MAX_LEN];
    char date[20];
    char place[MAX_LEN];
};

struct Guest {
    char name[MAX_LEN];
    char email[MAX_LEN];
};

void clearInput() {
    while (getchar() != '\n');
}

void showMenu() {
    printf("\n--- EVENT PLANNING SYSTEM ---\n");
    printf("1. Create event\n");
    printf("2. Add guest\n");
    printf("3. Show invitations\n");
    printf("4. Exit\n");
    printf("Choose option: ");
}

int isEmpty(char str[]) {
    return str[0] == '\n';
}

int isValidDate(char date[])
{
    if (strlen(date) != 10)
        return 0;
    if (date[2] != '.' || date[5] != '.')
        return 0;
    return 1;
}

int isValidName(char str[]) {
    for (int i = 0; str[i] != '\0'; i++) {
        if ((str[i] >= 'A' && str[i] <= 'Z') ||
            (str[i] >= 'a' && str[i] <= 'z') ||
            str[i] == ' ') {
            continue;
        } else {
            return 0;
        }
    }
    return 1;
}


int main() {
    struct Event event;
    struct Guest guests[MAX_GUESTS];
    int guestCount = 0;
    int choice;
    int eventCreated = 0;
    size_t len;

    do
    {
        showMenu();
        if (scanf("%d", &choice) != 1)
        {
            printf("Invalid input. Enter a number.\n");
            clearInput();
            continue;
        }
        clearInput();


        switch (choice) {
            case 1:

                printf("Enter event name: ");
                fgets(event.namex, MAX_LEN, stdin);

                if (isEmpty(event.namex))
            {
                printf("Event name cannot be empty.\n");
                break;
            }

                printf("Enter event date (DD.MM.YYYY): ");
                fgets(event.date, 20, stdin);

                len = strlen(event.date);
               if (len > 0 && event.date[len - 1] == '\n')
           {
                event.date[len - 1] = '\0';
           }

               if(!isValidDate(event.date))
          {
               printf("Invalid date format.\n");
               break;
         }


                printf("Enter event place: ");
                fgets(event.place, MAX_LEN, stdin);

                if (isEmpty(event.place))
            {
                printf("Event place cannot be empty.\n");
                break;
            }

                eventCreated = 1;
                printf("Event created successfully.\n");
                break;

            case 2:
                if (!eventCreated)
            {
                    printf("Create event first.\n");
                    break;
            }
                if (guestCount >= MAX_GUESTS)
            {
                    printf("Guest list is full.\n");
                    break;
            }

                   printf("Enter guest name: ");
                   fgets(guests[guestCount].name, MAX_LEN, stdin);
                   len = strlen(guests[guestCount].name);
                   if(len > 0 && guests[guestCount].name[len-1] == '\n')
                   guests[guestCount].name[len-1] = '\0';

                   if (strlen(guests[guestCount].name) == 0)
            {
                   printf("Guest name cannot be empty.\n");
                   break;
            }

if (!isValidName(guests[guestCount].name)) {
    printf("Guest name can contain only letters and spaces.\n");
    break;
}


                printf("Enter guest email: ");
                fgets(guests[guestCount].email, MAX_LEN, stdin);
                if (strchr(guests[guestCount].email, '@') == NULL)
            {
                printf("Invalid email format.\n");
                break;
            }
                guestCount++;
                printf("Guest added successfully.\n");
                break;


                case 3:
                if (!eventCreated || guestCount == 0)
            {
                    printf("No event or guests available.\n");
                    break;
            }
                for (int i = 0; i < guestCount; i++) {
                    printf("\n--- Invitation ---\n");
                    printf("Dear %s", guests[i].name);
                    printf("You are invited to: %s", event.namex);
                    printf("Date: %s", event.date);
                    printf("Place: %s", event.place);
                    printf("------------------\n");
            }
                break;

            case 4:
                printf("Program terminated.\n");
                break;

            default:
                printf("Invalid choice.\n");
        }

    } while (choice != 4);

    return 0;
}
