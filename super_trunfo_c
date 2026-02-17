#include <stdio.h>

int main() {

    // ===== CARTA 1 =====
    char estado1[50], codigo1[20], nome1[50];
    unsigned long int populacao1;
    float area1, pib1;
    int pontos1;

    // ===== CARTA 2 =====
    char estado2[50], codigo2[20], nome2[50];
    unsigned long int populacao2;
    float area2, pib2;
    int pontos2;

    // ===== ENTRADA CARTA 1 =====
    printf("=== Carta 1 ===\n");
    printf("Estado: ");
    scanf(" %[^\n]", estado1);

    printf("Codigo: ");
    scanf(" %s", codigo1);

    printf("Nome da cidade: ");
    scanf(" %[^\n]", nome1);

    printf("Populacao: ");
    scanf("%lu", &populacao1);

    printf("Area (km2): ");
    scanf("%f", &area1);

    printf("PIB: ");
    scanf("%f", &pib1);

    printf("Numero de pontos turisticos: ");
    scanf("%d", &pontos1);


    // ===== ENTRADA CARTA 2 =====
    printf("\n=== Carta 2 ===\n");
    printf("Estado: ");
    scanf(" %[^\n]", estado2);

    printf("Codigo: ");
    scanf(" %s", codigo2);

    printf("Nome da cidade: ");
    scanf(" %[^\n]", nome2);

    printf("Populacao: ");
    scanf("%lu", &populacao2);

    printf("Area (km2): ");
    scanf("%f", &area2);

    printf("PIB: ");
    scanf("%f", &pib2);

    printf("Numero de pontos turisticos: ");
    scanf("%d", &pontos2);


    // ===== CALCULOS =====
    float densidade1 = populacao1 / area1;
    float densidade2 = populacao2 / area2;

    float pib_per_capita1 = pib1 / populacao1;
    float pib_per_capita2 = pib2 / populacao2;

    // Inverso da densidade
    float inv_dens1 = 1.0 / densidade1;
    float inv_dens2 = 1.0 / densidade2;

    // Super Poder
    float super1 = (float)populacao1 + area1 + pib1 + pontos1 +
                   pib_per_capita1 + inv_dens1;

    float super2 = (float)populacao2 + area2 + pib2 + pontos2 +
                   pib_per_capita2 + inv_dens2;


    // ===== COMPARACOES =====
    printf("\n=== Comparacao de Cartas ===\n\n");

    printf("Populacao: Carta 1 venceu (%d)\n", populacao1 > populacao2);
    printf("Area: Carta 1 venceu (%d)\n", area1 > area2);
    printf("PIB: Carta 1 venceu (%d)\n", pib1 > pib2);
    printf("Pontos Turisticos: Carta 1 venceu (%d)\n", pontos1 > pontos2);

    // Regra especial: menor densidade vence
    printf("Densidade Populacional: Carta 1 venceu (%d)\n", densidade1 < densidade2);

    printf("PIB per Capita: Carta 1 venceu (%d)\n", pib_per_capita1 > pib_per_capita2);
    printf("Super Poder: Carta 1 venceu (%d)\n", super1 > super2);

    return 0;
}
