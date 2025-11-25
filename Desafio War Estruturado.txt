/*
 * PROJETO: Desafio War Estruturado - Tema 1
 * DESCRIÇÃO: Sistema de cadastro de territórios utilizando Structs em C.
 * OBJETIVO: Armazenar e exibir dados de 5 territórios (Nome, Cor, Tropas).
 * DATA: 2023
 */

#include <stdio.h>
#include <string.h>

// Definição da constante para o número máximo de territórios
#define MAX_TERRITORIOS 5

/* * STRUCT TERRITORIO
 * Define a estrutura de dados composta para representar um território no jogo.
 */
struct Territorio {
    char nome[30];
    char cor[10];
    int tropas;
};

int main() {
    // Vetor de estruturas para armazenar os dados do jogo
    struct Territorio territorios[MAX_TERRITORIOS];
    int i;

    printf("=== DESAFIO WAR ESTRUTURADO: CADASTRO ===\n\n");

    // --- ETAPA 1: ENTRADA DE DADOS ---
    for (i = 0; i < MAX_TERRITORIOS; i++) {
        printf("--- Configurando Território %d/%d ---\n", i + 1, MAX_TERRITORIOS);

        // Leitura do Nome (com proteção de buffer)
        printf("Nome do território: ");
        scanf(" %[^\n]", territorios[i].nome);

        // Leitura da Cor
        printf("Cor do exército: ");
        scanf(" %[^\n]", territorios[i].cor);

        // Leitura das Tropas
        printf("Quantidade de tropas: ");
        scanf("%d", &territorios[i].tropas);
        
        printf("\n"); 
    }

    printf("==========================================\n");
    printf("      STATUS DOS TERRITÓRIOS\n");
    printf("==========================================\n");

    // --- ETAPA 2: EXIBIÇÃO DE DADOS ---
    for (i = 0; i < MAX_TERRITORIOS; i++) {
        printf("ID: %d | Nome: %-15s | Cor: %-8s | Tropas: %d\n", 
               i + 1, 
               territorios[i].nome, 
               territorios[i].cor, 
               territorios[i].tropas);
    }
    printf("==========================================\n");

    return 0;
}