# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:

    #include <stdio.h>

    int main()
    {
    int p = 23, g = 5;
    int privateA = 6, privateB = 15;
    int publicA, publicB;
    int secretA, secretB;

    publicA = 1;
    for (int i = 0; i < privateA; i++)
        publicA = (publicA * g) % p;

    publicB = 1;
    for (int i = 0; i < privateB; i++)
        publicB = (publicB * g) % p;

    printf("Public Key of Alice: %d\n", publicA);
    printf("Public Key of Bob: %d\n", publicB);

    secretA = 1;
    for (int i = 0; i < privateA; i++)
        secretA = (secretA * publicB) % p;

    secretB = 1;
    for (int i = 0; i < privateB; i++)
        secretB = (secretB * publicA) % p;

    printf("Shared Secret Key of Alice: %d\n", secretA);
    printf("Shared Secret Key of Bob: %d\n", secretB);

    if (secretA == secretB)
        printf("Key Exchange Successful!\n");
    else
        printf("Key Exchange Failed!\n");

    return 0;
    }



## Output:
<img width="736" height="546" alt="image" src="https://github.com/user-attachments/assets/e9db3717-f149-406c-b17b-e61353dac42b" />
<img width="746" height="445" alt="image" src="https://github.com/user-attachments/assets/bf3373f0-a966-4099-a895-5431d2452a6e" />



## Result:
  The program is executed successfully.

