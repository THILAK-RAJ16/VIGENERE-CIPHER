# VIGENERE

```text
VIGENERE-CIPHER
EX. NO: 4
Date:30/10/2026
IMPLEMETATION OF VIGENERE CIPHER
AIM:
To implement the Vigenere Cipher substitution technique using C program.
DESCRIPTION:
To encrypt, a table of alphabets can be used, termed a tabula recta, Vigenère square, or Vigenère table. It consists of the alphabet written out 26 times in different rows, each alphabet shifted cyclically to the left compared to the previous alphabet, corresponding to the 26 possible Caesar ciphers. At different points in the encryption process, the cipher uses a different alphabet from one of the rows. The alphabet used at each point depends on a repeating keyword. Each row starts with a key letter. The remainder of the row holds the letters A to Z. For successive letters of the message, successive letters of the key string are used to encipher each message letter using its corresponding key row.
ALGORITHM:
STEP-1: Arrange the alphabets in row and column of a 26*26 matrix.
STEP-2: Circulate the alphabets in each row to position left such that the first letter is attached to last.
STEP-3: Repeat this process for all 26 rows and construct the final key matrix.
STEP-4: The keyword and the plain text is read from the user.
STEP-5: The characters in the keyword are repeated sequentially so as to match with that of the plain text.
STEP-6: Pick the first letter of the plain text and that of the keyword as the row indices and column indices respectively.
STEP-7: The junction character where these two meet forms the cipher character.
STEP-8: Repeat the above steps to generate the entire cipher text.
PROGRAM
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
OUTPUT
RESULT
The program is executed successfully
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
