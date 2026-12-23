# Programação Genérica em Java

Exercício de Java sobre programação genérica (generics): classes e métodos parametrizados por tipo, com restrições `extends Comparable` e uso de herança com coleções.

## O que foi implementado

- `Pair<T, U>`: par genérico de dois valores, em que ambos os tipos precisam implementar `Comparable`. A classe implementa `Comparable<Pair<T, U>>`, comparando primeiro pelo primeiro elemento e, em caso de empate, pelo segundo.
- `ArrayAlg`: métodos estáticos genéricos `getMin` e `getMax`, que retornam o menor e o maior `Pair` de um array (ou `null` se o array for vazio ou nulo).
- `Employee` e `Manager`: `Employee` implementa `Comparable<Employee>` (comparação por nome) e `Manager` herda de `Employee`, mostrando que um `Manager` pode ser adicionado a um `ArrayList<Employee>`.
- `Main`: cria pares com tipos diferentes (`Pair<String, Integer>` e `Pair<Double, Character>`) e adiciona um `Manager` a uma lista de `Employee`, imprimindo os resultados.

## Tecnologias

- Java (projeto criado no IntelliJ IDEA)

## Estrutura

```
src/
├── ArrayAlg.java
├── Employee.java
├── Main.java
├── Manager.java
└── Pair.java
```

## Como executar

Na raiz do repositório:

```bash
javac -d out src/*.java
java -cp out Main
```

## Autor

Aquiles Ascar
