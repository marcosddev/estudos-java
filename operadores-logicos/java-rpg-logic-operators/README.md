#  Character Status Checker 

Este repositório contém um projeto prático focado no domínio de **operadores lógicos** na linguagem **Java**. O objetivo do projeto foi criar regras de negócio combinando diferentes estados booleanos para determinar as condições e ações de um personagem.

## Objetivo do Desafio
Exercitar a construção de expressões lógicas utilizando os operadores:
* **`&&` (AND / E):** Retorna `true` apenas se todas as condições forem verdadeiras.
* **`||` (OR / OU):** Retorna `true` se pelo menos uma das condições for verdadeira.
* **`!` (NOT / Negação):** Inverte o valor booleano atual.

##  Cenário do Personagem
O programa inicia com as seguintes condições estáticas de inventário e saúde:
* `hasShield = true` (Possui escudo)
* `hasWeapon = true` (Possui arma)
* `isInjured = false` (Não está ferido)
* `hasPotion = false` (Não possui poção)

A partir dessas variáveis, foram criadas expressões para validar os seguintes status:
1. **Can Fight (Pode Lutar):** Se possui arma **E** não está ferido.
2. **Needs Healing (Precisa de Cura):** Se está ferido **OU** se está sem escudo.
3. **Is Vulnerable (Está Vulnerável):** Se não possui escudo **E** não possui arma.
4. **Should Use Potion (Deve usar poção):** Se possui poção **E** está ferido.
5. **Ready for Battle (Pronto para Batalha):** Se possui arma **E** possui escudo **E** não está ferido.

##  Tecnologias Utilizadas
* **Java 8+**

---
*Projeto desenvolvido puramente para fins de estudo, fixação de lógica booleana e fundamentos de programação.*
