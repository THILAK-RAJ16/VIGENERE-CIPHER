# Experiment 4: Implementation of Vigenere Cipher

**Date:** 30-10-2026  
**Language:** C

## Aim
To implement the Vigenere cipher substitution technique using a C program.

## Description
The Vigenere cipher uses a repeating keyword to select a sequence of Caesar-style alphabet shifts. Each plaintext character is encrypted using the corresponding keyword character. Decryption reverses the shift.

## Algorithm
1. Construct the Vigenere table by writing the alphabet in 26 cyclically shifted rows.
2. Read the plaintext and keyword.
3. Repeat the keyword as needed to cover the alphabetic characters in the message.
4. Use the plaintext and keyword letters to determine each ciphertext character.
5. Repeat the process with reverse shifts to recover the plaintext.
6. Display the encrypted and decrypted messages.

## Program
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void encrypt(char text[], char key[]) {
    int j = 0;
    int keyLen = strlen(key);
    for (int i = 0; text[i] != '\0'; i++) {
        if (isalpha(text[i])) {
            char base = isupper(text[i]) ? 'A' : 'a';
            text[i] = (text[i] - base + toupper(key[j % keyLen]) - 'A') % 26 + base;
            j++;
        }
    }
}

void decrypt(char text[], char key[]) {
    int j = 0;
    int keyLen = strlen(key);
    for (int i = 0; text[i] != '\0'; i++) {
        if (isalpha(text[i])) {
            char base = isupper(text[i]) ? 'A' : 'a';
            text[i] = (text[i] - base - toupper(key[j % keyLen]) + 'A' + 26) % 26 + base;
            j++;
        }
    }
}

int main() {
    char message[100], key[100];
    printf("Enter the message: ");
    fgets(message, sizeof(message), stdin);
    message[strcspn(message, "\n")] = '\0';
    printf("Enter the key: ");
    scanf("%99s", key);

    encrypt(message, key);
    printf("Encrypted Message: %s\n", message);
    decrypt(message, key);
    printf("Decrypted Message: %s\n", message);
    return 0;
}
```

## Sample Output
For message `ATTACKATDAWN` and key `LEMON`:
```text
Encrypted Message: LXFOPVEFRNHR
Decrypted Message: ATTACKATDAWN
```

![Vigenere Cipher sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. The displayed run is illustrative.

## Result
The program is executed successfully.
