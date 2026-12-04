# Prova prática de Estrutura de Dados - 2026.2
Template para a prova prática da disciplina de Estrutura de Dados do curso de Tecnologia em Análise e Desenvolvimento de Sistemas, semestre 2026.2.

## Ambiente de desenvolvimento
Abra o repositório no VS Code e escolha **Reabrir no Contêiner** quando solicitado. O ambiente instala o JDK 21 e a extensão Java do VS Code. Para conferir a instalação, abra o terminal integrado e execute:

```bash
java -version
javac -version
```

## Criar e executar uma solução
Crie sua classe dentro de `src/main/java/br/com/edl20262/aplicacoes/`. O nome do arquivo deve corresponder ao nome da classe pública. Por exemplo, para `RespostaProva.java`, use o pacote e método principal:

```java
package br.com.edl20262.aplicacoes;

public class RespostaProva {
	public static void main(String[] args) {
		// Implemente a solução da prova aqui.
	}
}
```

No terminal integrado, compile a classe (e as classes de estruturas que ela utilizar) com:

```bash
mkdir -p target/prova-classes
javac -d target/prova-classes -sourcepath src/main/java src/main/java/br/com/edl20262/aplicacoes/RespostaProva.java
```

Execute informando o nome completo da classe:

```bash
java -cp target/prova-classes br.com.edl20262.aplicacoes.RespostaProva
```

Para testar com um arquivo de entrada, crie `entrada.txt` na raiz do repositório e redirecione-o para a entrada padrão do programa:

```bash
java -cp target/prova-classes br.com.edl20262.aplicacoes.RespostaProva < entrada.txt
```

Se alterar o código, repita a compilação antes de executar novamente. Ajuste `RespostaProva` no caminho do arquivo, na declaração da classe e no nome completo usado no comando para corresponder à sua solução. O diretório `target/` é ignorado pelo Git.

## Exemplos do projeto
O repositório também contém aplicações de demonstração e pode ser compilado com Maven:

```bash
mvn clean compile
```

Para executar a demonstração de árvore binária diretamente com `java` e `javac`:

```bash
mkdir -p target/classes
javac -d target/classes -sourcepath src/main/java src/main/java/br/com/edl20262/aplicacoes/DemoArvoreApplication.java
java -cp target/classes br.com.edl20262.aplicacoes.DemoArvoreApplication
```
