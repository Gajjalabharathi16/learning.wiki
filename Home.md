#include <stdio.h>

int main() {
    int arr[] = {2, 2, 1, 2, 2, 3, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    int count, i, j;

    for (i = 0; i < n; i++) {
        count = 0;

        // Count how many times arr[i] appears
        for (j = 0; j < n; j++) {
            if (arr[i] == arr[j])
                count++;
        }

        // Check if it is the majority element
        if (count > n / 2)   {
            printf("The majority element is: %d\n", arr[i]);
            return 0;
        }
    }

    printf("No majority element found.\n");
    return 0;
}
