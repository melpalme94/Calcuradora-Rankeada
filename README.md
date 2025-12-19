# 🏆 Calculadora de Partidas Rankeadas

Este projeto faz parte de um **desafio prático da DIO (Digital Innovation One)** e tem como objetivo aplicar conceitos fundamentais de **lógica de programação utilizando JavaScript**, simulando o cálculo de saldo e nível de um jogador em partidas ranqueadas.

O projeto foi desenvolvido com foco em **clareza de código**, **boas práticas** e **organização para portfólio**, sendo adequado para demonstração em entrevistas técnicas.

---

## 📌 Objetivo do Projeto

Criar uma função que:

* Receba como parâmetros a quantidade de **vitórias** e **derrotas** de um jogador
* Calcule o **saldo de partidas ranqueadas**
* Determine o **nível do jogador** com base no número de vitórias
* Exiba uma mensagem final formatada com o saldo e o nível

---

## 🧠 Regras de Classificação

O saldo é calculado da seguinte forma:

```
```

O nível do jogador é definido **exclusivamente pela quantidade de vitórias**:

| Vitórias     | Nível    |
| ------------ | -------- |
| Menor que 10 | Ferro    |
| 11 a 20      | Bronze   |
| 21 a 50      | Prata    |
| 51 a 80      | Ouro     |
| 81 a 90      | Diamante |
| 91 a 100     | Lendário |
| 101 ou mais  | Imortal  |

---

## 🛠️ Tecnologias Utilizadas

* **JavaScript (ES6+)**
* Execução via **Node.js**

---

## 📂 Estrutura do Repositório

```text
📦 calculadora-rankeadas
 ┣ 📜 index.js
 ┗ 📜 README.md
```

---

## ▶️ Como Executar o Projeto

### Pré-requisitos

* Ter o **Node.js** instalado na máquina

### Passo a passo

1. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/calculadora-rankeadas.git
```

2. Acesse a pasta do projeto:

```bash
cd calculadora-rankeadas
```

3. Execute o arquivo JavaScript:

```bash
node index.js
```

---

## 📤 Exemplo de Saída

```text
O Herói tem de saldo de 55 está no nível de Ouro
```

---

## 🧪 Conceitos Aplicados

Este projeto demonstra o uso prático de:

* Variáveis
* Operadores aritméticos
* Estruturas condicionais (`if / else if / else`)
* Funções
* Retorno e exibição de dados

---

## 🚀 Possíveis Melhorias Futuras

* Entrada de dados via terminal (stdin)
* Refatoração utilizando `switch case`
* Validação de valores negativos
* Interface gráfica simples

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais como parte da formação em **Lógica de Programação e JavaScript** na plataforma **DIO**.

---

⭐ Se este projeto te ajudou ou serviu como referência, considere dar uma estrela no repositório!
