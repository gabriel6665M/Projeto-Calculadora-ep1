# Projeto-Calculadora-ep1
Uma calculadora para fins empresariais usando a linguagem python 


def calculadora_gastos():
    print("=== Calculadora de Gastos Empresariais ===\n")

    gastos = {}
    while True:
        nome = input("Digite o nome da despesa (ou 'sair' para finalizar): ").strip()
        if nome.lower() == "sair":
            break

        try:
            valor = float(input(f"Digite o valor de {nome}: R$ "))
            gastos[nome] = gastos.get(nome, 0) + valor
        except ValueError:
            print("⚠️ Digite um valor válido!\n")

    print("\n--- Resumo dos Gastos ---")
    total = 0
    for despesa, valor in gastos.items():
        print(f"{despesa}: R$ {valor:.2f}")
        total += valor

    print(f"\n💰 Total de Gastos do Mês: R$ {total:.2f}")


# Executar a calculadora
if __name__ == "__main__":
    calculadora_gastos()
