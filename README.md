# 👨‍🏫 Aulas Techers

Material das aulas de programação que dou para alunos iniciantes na **Techers**. Cada aula fica em sua própria pasta, com o código usado em sala e um README explicando o conteúdo, como rodar e os erros mais comuns.

## 📚 Aulas

| Aula | Tema | Público | Tecnologias | Material |
|---|---|---|---|---|
| 🔮 **Oráculo da Sorte** | Back-end básico: servidor, rotas e parâmetros | Iniciantes de 13 a 17 anos | Python, FastAPI | [Ver aula](ORACULO/) |
| 🔁 **Loops em JavaScript** | Laços de repetição `for` e `while` | Aluno começando a programar | JavaScript, Node.js | [Ver aula](AULA%20LOOPS/) |
| 🎓 **Estude++** | Criar um app com a ajuda de IA | Aula de Apps com IA | HTML, CSS, JavaScript, Gemini Canvas | [Ver aula](AULA%20INFORMATICA/) |

### 🔮 Oráculo da Sorte

Aula experimental de 30 minutos para apresentar o **back-end**. Os alunos criam um pequeno servidor em FastAPI que responde uma previsão aleatória a cada acesso e, se o nome for colocado no endereço, uma previsão personalizada.

- Explica servidor, rota, lógica e parâmetro com a **analogia do restaurante** (cozinha, cardápio, receita e pedido personalizado)
- Rotas `/`, `/sorte` e `/sorte/{nome}`, usando `random.choice` e `if`
- Mostra a documentação automática do FastAPI em `/docs`

```bash
cd ORACULO
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd oraculo-pronto && uvicorn main:app --reload
```

### 🔁 Loops em JavaScript

Aula particular para um aluno que está começando agora. Parte de uma revisão do que ele já sabia e chega, passo a passo, a exercícios que juntam loops com `if/else`.

- Revisão de variáveis, operadores (`+=`, `++`, `%`) e `if/else`
- Por que usar loops, `for` (contagens, tabuada) e `while` (juntar dinheiro até uma meta)
- Exercícios de par ou ímpar e múltiplos, e um desafio final
- Alerta sobre o **loop infinito** e como pará-lo com Ctrl+C

```bash
cd "AULA LOOPS"
node loops.js
```

### 🎓 Estude++

App escolar criado na **aula de Apps com IA**: a turma descreveu a ideia e foi construindo o app junto com o **Gemini Canvas**, testando e pedindo ajustes até chegar na versão final. É um "portal do aluno" com quatro ferramentas:

- ⏱️ **Foco Total:** cronômetro Pomodoro que conta os ciclos de estudo
- 🧮 **Calculadora de Notas:** quanto falta tirar na 4ª prova para fechar a média
- 📅 **Contfalta:** controle de faltas por matéria, com semáforo de alerta
- 🔮 **Tarô da Prova:** um oráculo divertido que diz se precisa estudar

Para usar, é só abrir o `AULA INFORMATICA/index.html` no navegador (precisa de internet).

## 📁 Estrutura

```
AULASTECHERS/
├── ORACULO/
│   ├── oraculo-pronto/
│   │   └── main.py
│   ├── requirements.txt
│   └── README.md
├── AULA LOOPS/
│   ├── loops.js
│   └── README.md
└── AULA INFORMATICA/
    ├── index.html
    └── README.md
```

## 🛠️ Pré-requisitos

| Aula | Precisa de |
|---|---|
| Oráculo da Sorte | [Python 3](https://www.python.org/) |
| Loops em JavaScript | [Node.js](https://nodejs.org/) |
| Estude++ | só um navegador com internet |

---

Aulas preparadas por **Isac Alves** ([@LHAMA-prog](https://github.com/LHAMA-prog)), estudante de Sistemas de Informação na UFU.
