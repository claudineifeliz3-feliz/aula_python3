# aula_python3
import random

opcoes = ["pedra", "papel", "tesoura"]
icones = {"pedra": "✊", "papel": "✋", "tesoura": "✌️"}

placar = {"voce": 0, "computador": 0, "empates": 0}

print("=" * 40)
print("  ✊ ✋ ✌️  PEDRA, PAPEL, TESOURA!")
print("=" * 40)

while True:
    print("\nEscolha:")
    print("  1 - ✊ Pedra")
    print("  2 - ✋ Papel")
    print("  3 - ✌️  Tesoura")
    print("  0 - Sair")

    escolha = input("\nSua opção: ").strip()

    if escolha == "0":
        break
    elif escolha not in ["1", "2", "3"]:
        print("❌ Opção inválida! Digite 1, 2 ou 3.")
        continue

    jogada_voce = opcoes[int(escolha) - 1]
    jogada_pc = random.choice(opcoes)

    print(f"\n  Você:       {icones[jogada_voce]} {jogada_voce.capitalize()}")
    print(f"  Computador: {icones[jogada_pc]} {jogada_pc.capitalize()}")

    if jogada_voce == jogada_pc:
        print("  🟡 Empate!")
        placar["empates"] += 1
    elif (
        (jogada_voce == "pedra" and jogada_pc == "tesoura") or
        (jogada_voce == "papel" and jogada_pc == "pedra") or
        (jogada_voce == "tesoura" and jogada_pc == "papel")
    ):
        print("  ✅ Você ganhou!")
        placar["voce"] += 1
    else:
        print("  ❌ Computador ganhou!")
        placar["computador"] += 1

    print(f"\n  Placar → Você: {placar['voce']} | PC: {placar['computador']} | Empates: {placar['empates']}")

print("\n" + "=" * 40)
print("  Resultado final:")
print(f"  Você:       {placar['voce']} vitória(s)")
print(f"  Computador: {placar['computador']} vitória(s)")
print(f"  Empates:    {placar['empates']}")
print("=" * 40)
print("  Obrigado por jogar! 👋")
