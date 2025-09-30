# Trilha Lua Iniciante - Symon Bezerra
## Módulo I - Lua Básico → Introdução à linguagem Lua

Seja bem vindo ao mundo da programação em Lua, a linguagem brasileira. Você dará seus primeiros passos em programação através dos tutoriais disponíveis neste módulo.

### O que é a linguagem Lua?

A linguagem Lua (ou *o* Lua, quando referindo-se ao interpretador, ou seja, o programa que executa códigos Lua), como o próprio nome já indica, é uma linguagem brasileira criada em 1993 na PUCRio, pelos cientistas brasileiros Luiz Henrique de Figueredo, Roberto Ierusalismchy e Waldermar Celes. Ela é conhecida principalmente por ser uma linguagem de *scripting*, isto é, uma técnica onde adicionamos funcionalidades novas a programas existentes com roteiros (*scripts*) de programação. Alguns dos exemplos mais conhecidos de *scripting* em Lua são o *Adobe Lightroom* e os jogos *Roblox* e *World of Warcraft*.

Tendo seu interpretador C (mais especificamente em ANSI C, o que a torna mais fácil de ser implementada em diversos sistemas), ela é considerada uma *glue language*, isto é, uma "cola" que une diversos programas, oferecendo uma abordagem mais simples e dinâmica do que a proposta robusta, porém às vezes engessada, da sua linguagem mãe.

Algumas das características da linguagem Lua que a tornam bastante especial são:

- **Simplicidade**: a sua biblioteca padrão (*stdlib*, ou <em>**st**andar**d** **lib**rary</em>) possui poucas, porém poderosas funcionalidades, tornando fácil a tarefa de estender as capacidades do Lua. Além disso, a linguagem possui, na sua implementação Linux 64-bit, o tamanho de apenas 220 KB.
- **Estensibilidade**: por ser simples, o Lua pode criar *frameworks* (conjuntos de trabalho) específicos para diversos domínios de atuação, tanto através do Lua quanto através da API C (isto é, estender o interpretador Lua através de código escrito em C).
- **Eficiência**: alguns *benchmarks* mostram o Lua como uma das linguagens de *scripting* mais performáticas, superando inclusive o Python.
- **Portabilidade**: por ser escrito em ANSI C, o Lua pode ser compilado e executado em vários sistemas operacionais.

Outra característica fundamental é que a linguagem é bastante simples - em quase tudo que ela se propõe, ela segue uma filosofia de *fazer pouco, mas fazer bonito*, permitindo que o código seja estendido para realizar diversas tarefas.

> Seguindo a 4º edição do PIL usaremos como referência a versão 5.3 do Lua. Porém, as versões seguintes, como a 5.4, são compatíveis com as funcionalidades da versão referenciada pelo livro.

### O primeiro programa: *Hello World*

Vamos escrever o nosso primeiro programa em Lua, o programa *Hello World* ("olá, mundo!"). Ele foi convencionado pelo cientista canadense Brian Kernighan nos anos 70. Vejamos como implementá-lo em Lua.

Crie um arquivo chamado `helloWorld.lua` e escreva o seguinte conteúdo:

```lua
print('Hello World')
```

Entendamos a estrutura do programa: chamamos a função `print`, que imprime um texto na saída padrão (*stdout*, ou <em>**st**an**d**ard **out**put</em>). À função `print` passamos um texto delimitado por aspas simples ou duplas. Qualquer texto pode ser passado à função `print` como por exemplo:

```lua
print('A lua me traiu...') -- é, eu não ia perder essa
```

> Em um código Lua, podemos definir comentários, isto é, conteúdos que serão ignorados pelo interpretador com `--`. Podemos definir também comentários de múltiplas linhas com:

```lua
--[[
Este é um comentário de múltiplas linhas.
Assim, podemos escrever um bloco de texto maior!
--]]
print('Hello World')
```

Podemos executar o código com o comando `lua helloWorld.lua` em um terminal. Experimente fazê-lo. Parabéns, você acaba de executar seu primeiro código em Lua!

Vamos incrementar o nosso programa para receber o nome do usuário:

```lua
print('Olá mundo! Qual é o seu nome?')
name = io.read() -- o programa fica esperando até que um nome seja digitado
print('Olá,', name)
```

Nesse caso, usaremos a função `read` (leitura) do módulo `io` (<em>**i**nput/**o**utput</em>, entrada/saída), que será armazenada na variável `name`. Por fim, será impresso o texto "Olá, (nome do usuário)".

### Bônus: a tabela `arg`

Programas de terminais podem receber argumentos, como é o caso do comando `lua helloWorld.lua`. Isso se dá através da tabela `arg` (no mundo C, isso seria chamado de `argv`, ou *argument values*) Experimente o seguinte código no arquivo `helloWorld.lua` executando com o comando `lua helloWorld.lua [seu nome]`:

```lua
print('Hello,', arg[1]) -- tabela `arg` coleta todos os argumentos passados ao programa após `lua [script]`

--[[
De 1 em diante, podem ser coletados os argumentos passados após o nome do script. Nestes caso, o argumento 0 é o nome do script e o argumento -1, o comando `lua`.
--]]
```

Aprenderemos mais sobre argumentos e tabelas nos próximos conteúdos. No próximo tutorial, aprenderemos mais sobre variáveis e tipos de dados. Bons estudos!