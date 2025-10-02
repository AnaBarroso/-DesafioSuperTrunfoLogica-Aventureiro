# -DesafioSuperTrunfoLogica-Aventureiro
aventureiro
// Desafio Super Trunfo - Lógica (Aventureiro)

#include <stdio.h>
#include <string.h>

int main() {
    // Informações carta 1
    char Pais1[50];   
    int Populacao1;   
    float Areaemkm1;   
    float PIB1;   
    int NumeroDePontosTuristicos1;   
    float DensidadeDemografica1;   

    // Entrada de dados (Carta 1)
    printf("\nDigite os dados da carta 1 (cadastro)\n");

    printf("Digite o nome do país: ");
    scanf(" %s", Pais1);
    printf("Digite o número de habitantes do país (população): ");
    scanf("%d", &Populacao1);
    printf("Digite a área do país em quilômetros quadrados (km²): ");
    scanf("%f", &Areaemkm1);
    printf("Digite o Produto Interno Bruto do país (PIB): ");
    scanf("%f", &PIB1);
    printf("Digite a quantidade de pontos turísticos no país: ");
    scanf("%d", &NumeroDePontosTuristicos1);

    // Cálculo da Densidade Demográfica (Carta 1)
    DensidadeDemografica1 = Populacao1 / Areaemkm1;

    // Saída de dados (Carta 1)
    printf("\nCarta Super Trunfo 1\n");
    printf("País: %s\n", Pais1);
    printf("População: %d\n", Populacao1);
    printf("Área: %.2f km²\n", Areaemkm1);
    printf("PIB: %.2f bilhões de reais\n", PIB1);
    printf("Número de Pontos Turísticos: %d\n", NumeroDePontosTuristicos1);
    printf("Densidade Demográfica: %.2f hab/km²\n", DensidadeDemografica1);

    // Informações carta 2
    char Pais2[50];   
    int Populacao2;   
    float Areaemkm2;   
    float PIB2;   
    int NumeroDePontosTuristicos2;   
    float DensidadeDemografica2;   

    // Entrada de dados (Carta 2)
    printf("\nDigite os dados da carta 2 (cadastro)\n");

    printf("Digite o nome do país: ");
    scanf(" %s", Pais2);
    printf("Digite o número de habitantes do país (população): ");
    scanf("%d", &Populacao2);
    printf("Digite a área do país em quilômetros quadrados (km²): ");
    scanf("%f", &Areaemkm2);
    printf("Digite o Produto Interno Bruto do país (PIB): ");
    scanf("%f", &PIB2);
    printf("Digite a quantidade de pontos turísticos no país: ");
    scanf("%d", &NumeroDePontosTuristicos2);
    
    // Cálculo da Densidade Demográfica (Carta 2)
    DensidadeDemografica2 = Populacao2 / Areaemkm2;

    // Saída de dados (Carta 2)
    printf("\nCarta Super Trunfo 2\n");
    printf("País: %s\n", Pais2);
    printf("População: %d\n", Populacao2);
    printf("Área: %.2f km²\n", Areaemkm2);
    printf("PIB: %.2f bilhões de reais\n", PIB2);
    printf("Número de Pontos Turísticos: %d\n", NumeroDePontosTuristicos2);
    printf("Densidade Demográfica: %.2f hab/km²\n", DensidadeDemografica2);

    // Comparações das Cartas
    printf("\nComparação de Cartas: %s x %s\n", Pais1, Pais2);

    int opcao;
    printf("*** SUPER TRUNFO - MENU DE COMPARAÇÃO ***\n");
    printf("1. População\n");
    printf("2. Área\n");
    printf("3. PIB\n");
    printf("4. Pontos Turísticos\n");
    printf("5. Densidade Demográfica\n");
    printf("Escolha o atributo para comparar: ");
    scanf("%d", &opcao);
    
    switch(opcao) {
        case 1: // População
            printf("Atributo escolhido: População\n");
            printf("%s: %d habitantes\n", Pais1, Populacao1);
            printf("%s: %d habitantes\n", Pais2, Populacao2);

            if(Populacao1 > Populacao2) {
                printf("Resultado: Carta 1 %s Venceu!\n", Pais1);
            } else if(Populacao1 < Populacao2) {
                printf("Resultado: Carta 2 %s Venceu!\n", Pais2);
            } else {
                printf("Houve um empate!\n");
            }
            break;

        case 2: // Área
            printf("Atributo escolhido: Área\n");
            printf("%s: %.2f km²\n", Pais1, Areaemkm1);
            printf("%s: %.2f km²\n", Pais2, Areaemkm2);

            if(Areaemkm1 > Areaemkm2) {
                printf("Resultado: Carta 1 %s Venceu!\n", Pais1);
            } else if(Areaemkm1 < Areaemkm2) {
                printf("Resultado: Carta 2 %s Venceu!\n", Pais2);
            } else {
                printf("Houve um empate!\n");
            }
            break;

        case 3: // PIB
            printf("Atributo escolhido: PIB (bilhões de reais)\n");
            printf("%s: %.2f bilhões de reais\n", Pais1, PIB1);
            printf("%s: %.2f bilhões de reais\n", Pais2, PIB2);

            if(PIB1 > PIB2) {
                printf("Resultado: Carta 1 %s Venceu!\n", Pais1);
            } else if(PIB1 < PIB2) {
                printf("Resultado: Carta 2 %s Venceu!\n", Pais2);
            } else {
                printf("Houve um empate!\n");
            }
            break;

        case 4: // Pontos Turísticos
            printf("Atributo escolhido: Pontos Turísticos\n");
            printf("%s: %d pontos turísticos\n", Pais1, NumeroDePontosTuristicos1);
            printf("%s: %d pontos turísticos\n", Pais2, NumeroDePontosTuristicos2);

            if(NumeroDePontosTuristicos1 > NumeroDePontosTuristicos2) {
                printf("Resultado: Carta 1 %s Venceu!\n", Pais1);
            } else if(NumeroDePontosTuristicos1 < NumeroDePontosTuristicos2) {
                printf("Resultado: Carta 2 %s Venceu!\n", Pais2);
            } else {
                printf("Houve um empate!\n");
            }
            break;

        case 5: // Densidade Demográfica
            printf("Atributo escolhido: Densidade Demográfica (menor vence!)\n");
            printf("%s: %.2f hab/km²\n", Pais1, DensidadeDemografica1);
            printf("%s: %.2f hab/km²\n", Pais2, DensidadeDemografica2);

            if(DensidadeDemografica1 < DensidadeDemografica2) { 
                printf("Resultado: Carta 1 %s Venceu!\n", Pais1);
            } else if(DensidadeDemografica1 > DensidadeDemografica2) {
                printf("Resultado: Carta 2 %s Venceu!\n", Pais2);
            } else {
                printf("Houve um empate!\n");
            }
            break;

        default:
            printf("Opção inválida!\n");
            break;
    }

    return 0;
}