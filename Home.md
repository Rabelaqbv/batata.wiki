# Caderno Python
Este é um exemplo de código em Python

`print("olá mundo")`

 Nenhum sistema operacional Windows ou interpretador Python deve ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version `

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digite python:

`python`

Para sair do prompt do python digite:

`exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação
`(TAB)`
## 2-Exerecicios de Programação
1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números

 Resposta: https://github.com/Rabelaqbv/batata/blob/main/multiplicador.py

2 - https://github.com/Rabelaqbv/batata/blob/main/idade2.py

## 3-Jogo RENPY
Perguntas:

3.1 - O que é RENPY?

R:Jogos de múltiplas escolhas, mas em 2d.

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R: Necessário instalar em um site Renpy, um arquivo com um jogo dentro(RENPY.EXE). Após isso, abrir o app e esperar a instalação.

3.3 - Qual o comando para criar um novo personagem?

R: "define [inicial do personagem] = Character("[coloque o nome do personagem]")"

3.4 - Como exibir a fala do personagem?

R:TAB [inicial do personagem] "Isso é um exemplo de fala!"

## 4 - Menu interativo RENPY
4.1 - Como Criar um menu interativo na Engine RENPY?

R:Primeiro temos que decidir a pergunta a ser feita, depois disso determinar as respostas, uma para sim e outra para não, após isso colocar aas ações a serem feitas depois da decisão tomada. A seguir um exemplo do código. menu:

`"Não vou matar aula.":`
    `jump aula1`

`"Sim,vamos vai ser legal.":`
    `jump aula2`
label aula1:

`b "Eu não faço essse tipo de coisa."`

`jump marry`
label aula2:

`b "Para onde iremos ir? O que vamos fazer?."`

`jump marry`
label marry:

`b "De qualquer modo é melhor ir para a aula"`

## 5 - Exercícios Python

5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário]. `nome=input ("Qual o seu nome?") print ('Seja bem vindo/a ' + nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.` f=input ("Qaul a temperatura em °F?") x=float (f) print (x) c= 5 * ((f-32) / 9) print (c)`

C = 5 * ((F-32) / 9).

5.3 - Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante

R: https://github.com/Rabelaqbv/batata/blob/main/seravogal.py
