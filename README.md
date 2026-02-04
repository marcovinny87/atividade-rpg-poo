# Atividade RPG - Programação Orientada a Objetos

## Descrição do que foi desenvolvido
Este projeto é um simulador de batalha de RPG desenvolvido em Python para aplicar conceitos fundamentais de POO. O código utiliza:
- **Herança**: Classes Guerreiro, Mago e Arqueiro herdam de uma classe base Personagem.
- **Polimorfismo**: Cada classe possui sua própria implementação do método de ataque.
- **Encapsulamento**: Lógica de vida, dano e cura centralizada na classe pai.

## Regras do Jogo
1. **Turnos**: Os personagens atacam em ordem sequencial (Marcos -> José -> João).
2. **Ataque Crítico**: Existe uma chance de 15% de qualquer ataque causar dano dobrado.
3. **Poção de Cura**: Se um personagem estiver com a vida baixa, ele usa uma poção que recupera 25 de vida (valor fixo), respeitando o limite máximo de vida inicial.
4. **Alvos**: Os ataques são direcionados a alvos aleatórios que ainda estejam vivos.
5. **Vitória**: O jogo termina automaticamente quando restar apenas um personagem de pé.

## Como executar o código
1. Certifique-se de ter o Python instalado.
2. Copie o código do arquivo principal (ex: `main.py`).
3. Execute o arquivo no seu terminal ou IDE (como VS Code ou PyCharm) usando o comando:
   ```bash
   python nome_do_arquivo.py
   
