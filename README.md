# Hotel Mirante da Montanha 🏔️

Sistema de gestão de um hotel fictício, feito em **Kotlin**, que roda no terminal. Depois do login, o funcionário acessa um menu com os serviços do hotel: reserva de quartos, cadastro de hóspedes, organização de eventos, orçamentos de ar-condicionado, abastecimento da frota e relatórios.

![Capa](https://github.com/user-attachments/assets/db6f9add-b131-4459-ae83-97781ccf7acb)

## 🧩 Módulos

| Módulo | O que faz |
|--------|-----------|
| **Login** | Pede usuário e senha, com até 3 tentativas |
| **Reserva de quartos** | Calcula o valor da estadia pela diária, quantidade de dias e categoria do quarto (S, E ou L), com 10% de taxa, e impede duas reservas no mesmo quarto |
| **Cadastro de hóspedes** | Cadastra (até 15), pesquisa por nome exato ou prefixo, lista de A a Z com data do cadastro, atualiza e remove |
| **Eventos** | Sugere o auditório pelo número de convidados, valida dia e horário e calcula garçons, buffet e o custo total |
| **Ar-condicionado** | Compara orçamentos de várias empresas, com desconto por quantidade e deslocamento |
| **Abastecimento** | Diz se compensa álcool ou gasolina (regra dos 70%) em dois postos e qual sai mais barato para um tanque de 42 L |
| **Relatórios** | Ocupação, hóspedes, eventos e receitas *(em desenvolvimento)* |

![Módulos](https://github.com/user-attachments/assets/f7511f5b-e4cc-46a1-9092-531729f1a3dc)

## 🛠️ Tecnologias

- Kotlin (JVM)
- Data classes e coleções (`mutableListOf`, `filter`, `find`, `sortedBy`, `minBy`/`maxBy`)
- `java.time` para data e hora do cadastro

## ▶️ Como rodar

Abra a pasta no IntelliJ IDEA e execute a função `main` do arquivo `Hotel.kt`.

## 📁 Estrutura

    ├── Hotel.kt                      # login e menu principal
    ├── ReservarQuartos.kt
    ├── CadastrarHospedes.kt
    ├── Eventos.kt
    ├── ArCondicionado.kt
    ├── AbastecimentoDeAutomoveis.kt
    └── Relatorio.kt

## 💬 Sobre o projeto

Esse projeto é o sistema de um hotel fictício, o Mirante da Montanha. A ideia foi pensar no dia a dia de quem trabalha na recepção e na administração e transformar cada tarefa num módulo do programa. Ao abrir, o sistema pede usuário e senha. Depois aparece um menu com tudo o que dá para fazer.

Na reserva de quartos, você informa o hóspede, o valor da diária, quantos dias ele vai ficar e a categoria do quarto, e o sistema calcula o total com 10% de taxa. Ele também não deixa reservar um quarto que já está ocupado. No cadastro de hóspedes dá para cadastrar, buscar pelo nome completo ou só pelo começo do nome, listar em ordem alfabética com a data do cadastro, atualizar e remover.

A parte de que mais gostei foi a de eventos. Você diz quantos convidados vêm, e o sistema escolhe o auditório (e quantas cadeiras extras colocar), confere se o dia e o horário são permitidos e calcula quantos garçons são necessários, quanto de café, água e salgados vai precisar e o custo total. Além disso, tem dois módulos de "compras": um compara orçamentos de empresas de ar-condicionado e mostra a mais barata, e o outro diz se compensa abastecer com álcool ou gasolina e em qual posto.

O módulo de relatórios ainda está em construção. A ideia é juntar tudo num resumo com ocupação dos quartos e receita do hotel.

### Tecnologias que usei

- **Kotlin:** a linguagem do projeto. O programa começa na função `main` do `Hotel.kt`, e cada módulo do menu é uma função num arquivo separado (`ReservarQuartos.kt`, `Eventos.kt`, `ArCondicionado.kt` etc.), o que deixa o código organizado por assunto.

- **Data classes:** cada "coisa" do hotel virou uma data class: `Reserva` (hóspede, quarto, diárias e valor), `Hospede` (nome e data do cadastro), `Evento` (contratante, dia, horário, duração, convidados e auditório), `Orcamento` e `Abastecimento`. Assim, cada registro fica com todas as informações juntas.

- **Coleções e funções de lista:** os dados ficam em listas na memória (`mutableListOf`). Usei `any` para não cadastrar o mesmo hóspede duas vezes, `find` para a busca exata, `filter` com `startsWith` para a busca por prefixo, `sortedBy` para a lista em ordem alfabética, `indexOfFirst` para atualizar e remover e `minBy`/`maxBy` para achar o orçamento mais barato e o mais caro.

- **Entrada do usuário e validações:** tudo é digitado no terminal com `readln()`. Usei `toIntOrNull()` no menu, laços `while` para pedir de novo quando a resposta é inválida (categoria do quarto, número do quarto, confirmação S/N) e `when` para escolher a opção do menu, o fator de preço de cada categoria e o horário-limite de cada dia da semana.

- **Regras de negócio e cálculos:** fator de preço por categoria de quarto, taxa de serviço, quantidade de garçons (um a cada 12 convidados mais um reforço pela duração), consumo de café, água e salgados por convidado, desconto por quantidade mínima de aparelhos e a regra de que o álcool só compensa se custar até 70% da gasolina. Os valores aparecem formatados com duas casas decimais (`"%.2f".format(...)`).

- **java.time:** no cadastro de hóspedes, guardo a data e a hora com `LocalDateTime.now()` e mostro no formato brasileiro com `DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm")`.
