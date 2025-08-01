# programar-em-c
verifica se um numero e primo
#include <stdio.h>

int main() {
    int num, i, primo;

    do {
        printf("Digite um número inteiro positivo (0 para sair): ");
        scanf("%d", &num);

        if (num == 0) {
            printf("Programa encerrado.\n");
            break;
        }

        if (num == 1) {
            printf("1 não é primo.\n");
            continue;
        }

        primo = 1;  // assumimos que é primo até prova contrária

        // Testa todos os números de 2 até num/2
        for (i = 2; i <= num / 2; i++) {
            if (num % i == 0) {   // Se num é divisível por i
                primo = 0;        // Não é primo
                break;            // Para o loop pois já achamos um divisor
            }
        }

        if (primo) {
            printf("%d é primo.\n", num);
        } else {
            printf("%d não é primo.\n", num);
        }

    } while (1);

    return 0;
}
