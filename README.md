# Compilador PCD (Flex + Bison → C++)

Compilador de uma linguagem própria, feito em equipe de 4 pessoas como projeto da faculdade (UFRRJ, 2025). O analisador léxico é escrito em Flex, o sintático e semântico em Bison, e a saída é código C++ de três endereços, que depois é compilado com `g++`.

*Team project: a compiler for a small C-like language, written with Flex and Bison, that emits three-address C++ code.*

## Exemplo

```c
int teste(int a, int b){
	int v;
	v = a + b;
	prt(v);
}

int main(){
	int a;
	int b;
	a = 1;
	b = 1;
	teste(a, b);
}
```

Palavras-chave da linguagem: `int`, `flt`, `boo`, `chr`, `str`, `vd` (tipos), `prt` (saída), `receba` (entrada), `whl`, `do`, `for`, `swc`/`cs`/`def` (switch), `brk`, `cnt`, `rtn`.

Há também uma extensão de VS Code com realce de sintaxe para arquivos `.pcd` (`pcd-1.0.1.vsix`).

## Como compilar e rodar

Requisitos: `flex` (ou `lex`), `bison` (ou `yacc`) e `g++`.

```bash
make            # gera o compilador e imprime o código C++ traduzido de ex.pcd
make build      # traduz ex.pcd, compila o C++ gerado e executa o programa
```

## Equipe

Projeto de 4 pessoas (veja os [contribuidores](https://github.com/Sukeru14/Compilador/graphs/contributors)). Minha parte (Rafael): tipo `char`, conversão implícita e explícita, `switch`, `break`/`continue` em `do-while`, geração dos temporários em ordem e a implementação de funções.

## Requisitos da disciplina

Este projeto tem como objetivo o desenvolvimento de uma **linguagem de programação** e seu respectivo **compilador**, atendendo aos requisitos definidos pelas etapas da disciplina.

### 🧱 Etapa 1 - Expressões e Tipos
- [x] Implementar suporte aos tipos primitivos: int, float, boolean, char
- [x] Implementar operadores aritméticos
- [x] Implementar operadores relacionais
- [x] Implementar operadores lógicos
- [x] Suporte à declaração e atribuição de variáveis
- [x] Conversão implícita e explícita de tipos

### 🧱 Etapa 2 - Controle e Estrutura
- [x] Implementar escopo global e blocos
- [x] Suporte a strings e concatenação
- [x] Comandos de entrada e saída
- [x] Comando `if`, `if/else`
- [x] Comandos de laço: `while`, `do/while`, `for`
- [x] Comando `switch`
- [x] Controle de laços: `break`, `continue`

### 🧱 Etapa Final - Funções e Extras
- [x] Suporte à declaração de funções
- [x] Matrizes e inicialização de matrizes
- [ ] Operadores compostos (ex: `+=`, `-=`)
- [x] Operadores unários (`++`, `--`, etc.)
- [x] Mecanismos de detecção de erros
- [ ] Implementar testes de integração da linguagem

### ✨ Extras (opcionais)
- [ ] Procedimentos (sem retorno)
- [ ] Ponteiros e referências
- [ ] Declaração implícita
- [ ] Inferência de tipos
- [ ] Matrizes associativas e fatias
- [ ] `foreach` e `break all`
