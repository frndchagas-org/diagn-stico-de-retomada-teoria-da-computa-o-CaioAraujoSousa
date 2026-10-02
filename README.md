[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/zHqjFsRx)
# Diagnóstico de retomada - Teoria da Computação

Esta atividade serve para mapear o que você já domina sobre linguagens formais, autômatos, gramáticas e computabilidade.

Responda individualmente. Use suas palavras. Se usar IA depois da primeira tentativa, registre o uso na seção 7.

## 1. Mapa do que eu lembro

Marque cada tópico como: lembro bem, lembro parcialmente, não lembro, nunca vi ou não tenho certeza.

- alfabeto: lembro bem
- cadeia: lembro bem
- linguagem: lembro parcialmente
- gramática: não lembro ou não vi
- autômato finito: lembro bem
- linguagem regular: lembro bem
- linguagem livre de contexto: lembro bem
- linguagem sensível ao contexto: nunca vi ou não tenho certeza
- linguagem irrestrita: nunca vi ou não tenho certeza
- hierarquia de Chomsky: lembro parcialmente
- computabilidade: lembro bem
- máquina de Turing: lembro bem

## 2. Definições com exemplo

Explique, com suas palavras e com um exemplo simples, usando o alfabeto `Sigma = {a, b}`.

1. O que é um alfabeto?
   {a, b} é basicamente o conjunto de símbolos "disponíveis" para serem usados
2. O que é uma cadeia?
   Basicamente qualquer sequencia fininita formada usando os símbolos do alfabeto. Seria algo como W = aba sendo W a cadeia, também chamada de palavra. O fecho de Klenee seria o conjunto de cadeias {a, b, ab, ba, aa, bb, aba, abb, baa, bab...}
3. O que é uma linguagem?
   É um conjunto das cadeias que seguem uma regra específica, tipo, uma linguagem L que só aceita cadeias que começam com a e terminam com b. L = {ab, abab, abb, aab...} se a cadeia faz parte dessa regra, ela faz parte dessa linguagem.
4. O que é uma gramática?
   Não sei ou não tenho certeza

## 3. Linguagens

Considere as linguagens:

```text
L1 = { w em {0,1}* | w termina com 01 }
L2 = { a^n b^n | n >= 0 }
L3 = { a^n b^n c^n | n >= 0 }
```

Para cada linguagem:

1. escreva três palavras que pertencem à linguagem;
   L1 = {01, 001, 101}
   L2 = {ab, aabb, aaabbb}
   L3 = {abc, aabbcc, aaabbbccc}
2. escreva duas palavras que não pertencem;
   L1 != {10, 110}
   L2 != {aab, abb}
   L3 != {aabc, abbc}
4. diga, se souber, em qual classe ela provavelmente se encaixa;
   L1 pertence à linguaguem regular
   L2 pertence à linguagem livre de contexto
   L3 não tenho certeza, mas acho que pertence à linguagem livre de contexto
6. explique o motivo em linguagem simples.
   L1 - Regular, pois não necessita de uma memória ou uma capacidade de máquina poderosa, visto que apenas precisa verificar se uma cadeia termina com 01, o que daria para fazer apenas com estados normais (5-upla) de um autômato finito.
   L2 - Livre de contexto, pois necessita de contagem em pilha, empilhando e contando o número de a's e desempilhando e contando o número de b's.
   L3 - Não tenho total certeza, mas acredito ser o mesmo motivo da L2.
Não há problema em dizer "não sei". Nesse caso, escreva o que te deixou em dúvida.

## 4. Autômato finito

Considere o autômato abaixo, sobre o alfabeto `{0,1}`:

```text
Estados: q0, q1, q2
Estado inicial: q0
Estado final: q2

Transições:
q0 --0--> q1
q0 --1--> q0
q1 --0--> q1
q1 --1--> q2
q2 --0--> q1
q2 --1--> q0
```

Responda:

1. Qual linguagem esse autômato parece reconhecer?
   Aparentemente, as cadeias que terminam com '01'
3. Execute manualmente as cadeias abaixo e diga se aceita ou rejeita:
   - `01` aceita, termina em q2
   - `101` aceita, termina em q2
   - `100` rejeita
   - `1101` aceita, termina em q2
   - `111` rejeita
4. Monte uma tabela curta mostrando o caminho dos estados para pelo menos duas cadeias.
Para a cadeia '01'
q0 --0--> q1
q1 --1--> q2
Para a cadeia '1101'
q0 --1--> q0
q0 --1--> q0
q0 --0--> q1
q1 --1--> q2

## 5. Gramática

Considere a gramática:

```text
S -> aS
S -> b
```

Responda:

1. Gere cinco cadeias produzidas por essa gramática.
   Cadeia 1: b
   Cadeia 2: ab
   Cadeia 3: aab
   Cadeia 4: aaab
   Cadeia 5: aaaab
3. Descreva a linguagem em palavras.
   É composta por cadeias que podem ter 0 ou mais a's e obrigatoriamente terminam com b.
4. Essa gramática parece regular, livre de contexto ou outra classe? Justifique de forma simples.
   Regular, não há necessidade de contagem, empilhamento para validar essa linguagem, estados de um autômato finito já são capazes de validar e aceitar.

## 6. Ponto de dificuldade

Escolha um tópico da lista inicial e escreva:
      Gramáticas e algumas linguagens como irrestrita e sensível
1. o que você entende dele;
   Eu entendo perfeitamente o lado do 'reconhecedor' (como ler cadeias através de Autômatos Finitos e Máquinas de Turing). Sei fazer o trace da máquina e validar se a palavra pertence ou não à linguagem.
2. onde você se confunde;
   Minha dificuldade é no lado 'gerador'. Fico confuso na hora de criar as regras de uma Gramática do zero para uma linguagem específica, e às vezes tenho dificuldade em olhar para as regras mais complexas que essa (S -> aS) e enxergar de imediato como ela funciona e qual autômato se encaixa ali.
3. que tipo de explicação ajudaria: desenho, exemplo, exercício guiado, analogia, prova passo a passo ou lista curta.
   Uma analogia clara entre as regras da gramática e as setas do autômato (ex: como converter um no outro) e alguns exercícios guiados de 'engenharia reversa', onde montamos a gramática a partir do desenho de um autômato finito.

## 7. Uso de IA, se houver

Se você usou IA depois da primeira tentativa, registre:

```text
Pergunta feita: O que era a gramática e como aprender para fazer a questão 5
Resumo da resposta: A explicação para você entender: Se o Autômato/Máquina de Turing é o policial que olha para a palavra e diz "Essa palavra está certa" (reconhecedor), a Gramática é a fábrica que produz as palavras (geradora). Ela é um conjunto de "regras de substituição" matemáticas. A gramática dada é:S -> aS S -> b. Lembra da analogia da "fábrica" que conversamos? Aqui, você tem a engrenagem inicial (S) e duas regras (opções) que você pode escolher a qualquer momento: Regra 1 (S -> aS): Produz a letra minúscula a e chama a engrenagem S de novo. (Isso cria um loop infinito de as).Regra 2 (S -> b): Produz a letra minúscula b e a engrenagem some. (Isso encerra a palavra).
Como eu verifiquei: 
O que eu alterei na minha resposta: Na verdade, depois da explicação não precisei alterar nada (pois não tinha feito), apenas fui capaz de responder, pois havia entendido.
O que ainda não entendi:
```

## Submissão no Moodle

Depois de finalizar, copie no Moodle:

```text
Repositório: diagn-stico-de-retomada-teoria-da-computa-o-CaioAraujoSousa
Commit final: Diagnostico Final (Entregue)
Autoavaliação: nível atual: Intermediário, maior dificuldade: Linguagens sensíveis, irrestritas e gramáticas e tópico que precisa ser retomado: Gramaticas, linguagens no geral.
```
