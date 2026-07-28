# Contagem de Frequência de Palavras

Implementação de um algoritmo para análise e contagem da frequência de palavras em um documento.

## Estrutura e Complexidade

A solução utiliza um **HashMap** para otimizar o tempo de execução e a busca por elementos:

* **Construção do mapa:** $O(n)$, onde $n$ é o total de palavras no texto.
* **Busca e atualização:** $O(1)$ por palavra individual.

Essa abordagem garante eficiência em relação a estruturas baseadas em listas (que exigiriam tempo $O(n)$ para cada busca), tornando o `HashMap` a escolha ideal para cenários com inserções, acessos e atualizações frequentes baseados em chave.

## Como Executar

Na pasta raiz do repositório, execute:

````java
java .\src\main\java\org\desviante\Main.java
```