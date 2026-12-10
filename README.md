# 9 Implementation of Encryption and Decryption - Code::Blocks
## IMPLEMENTATION OF ENCRYPTION AND DECRYPTION (RSA)

## 🎯 AIM
To implement encryption and decryption using C program.

## 🛠️ EQUIPMENTS REQUIRED
- Personal Computer
- C Compiler (`gcc` / Code::Blocks)

## 📋 ALGORITHM
1. Open Code::Blocks and create a new `.c` file ([`rsa_encryption.c`](./rsa_encryption.c)).
2. Build and run the program.
3. Enter two distinct prime numbers `p` and `q` (if invalid, `WRONG INPUT` is displayed).
4. Compute `n = p * q`, `t = (p - 1) * (q - 1)`, and pairs `(e, d)`.
5. Enter a message to encrypt and decrypt.
6. Verify the encrypted ciphertext and decrypted plaintext output.

## 💻 PROGRAM
> Source File: [`rsa_encryption.c`](./rsa_encryption.c)

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <string.h>

long int p, q, n, t, e[100], d[100], temp[100], m[100], en[100];
char msg[100];
int count = 0;

int prime(long int pr) {
    long int i;
    long int limit = (long int)sqrt((double)pr);
    if (pr <= 1) return 0;
    for (i = 2; i <= limit; i++) {
        if (pr % i == 0) return 0;
    }
    return 1;
}

long int cd(long int x) {
    long int k = 1;
    while (1) {
        k = k + t;
        if (k % x == 0) return (k / x);
    }
}

void ce(void) {
    long int i;
    int k = 0;
    for (i = 2; i < t; i++) {
        if (t % i == 0) continue;
        if (prime(i) == 1 && i != p && i != q) {
            e[k] = i;
            long int d_val = cd(e[k]);
            if (d_val > 0) {
                d[k] = d_val;
                k++;
            }
            if (k == 99) break;
        }
    }
    count = k;
}

void encrypt(void) {
    long int pt, ct, key = e[0], k;
    size_t i = 0, len = strlen(msg);
    while (i != len) {
        pt = m[i] - 96;
        k = 1;
        for (long int j = 0; j < key; j++) {
            k = (k * pt) % n;
        }
        temp[i] = k;
        ct = k + 96;
        en[i] = ct;
        i++;
    }
    en[i] = -1;
    printf("\nTHE ENCRYPTED MESSAGE IS:\n");
    for (i = 0; en[i] != -1; i++) {
        printf("%c", (char)en[i]);
    }
    printf("\n");
}

void decrypt(void) {
    long int pt, ct, key = d[0], k;
    size_t i = 0;
    while (en[i] != -1) {
        ct = temp[i];
        k = 1;
        for (long int j = 0; j < key; j++) {
            k = (k * ct) % n;
        }
        pt = k + 96;
        m[i] = pt;
        i++;
    }
    m[i] = -1;
    printf("\nTHE DECRYPTED MESSAGE IS:\n");
    for (i = 0; m[i] != -1; i++) {
        printf("%c", (char)m[i]);
    }
    printf("\n");
}

int main(void) {
    printf("ENTER FIRST PRIME NUMBER: ");
    fflush(stdout);
    if (scanf("%ld", &p) != 1 || prime(p) == 0) {
        printf("\nWRONG INPUT\n");
        return 1;
    }

    printf("ENTER ANOTHER PRIME NUMBER: ");
    fflush(stdout);
    if (scanf("%ld", &q) != 1 || prime(q) == 0 || p == q) {
        printf("\nWRONG INPUT\n");
        return 1;
    }

    printf("ENTER MESSAGE: ");
    fflush(stdout);
    if (scanf("%99s", msg) != 1) {
        return 1;
    }

    for (size_t i = 0; msg[i] != '\0'; i++) {
        m[i] = (long int)msg[i];
    }

    n = p * q;
    t = (p - 1) * (q - 1);
    ce();

    printf("\nPOSSIBLE VALUES OF e AND d ARE:\n");
    for (int i = 0; i < count && i < 5; i++) {
        printf("%ld\t%ld\n", e[i], d[i]);
    }

    encrypt();
    decrypt();
    return 0;
}
```

## 🖥️ OUTPUT
![RSA Encryption and Decryption Output](./exp9_output.png)

## ✅ RESULT
Thus, the encryption and decryption is implemented and the output is obtained and verified successfully.
