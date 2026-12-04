<div align="center">

# Deep Copy by Reflection

Português | [English](README.en.md)

Implementação genérica de **cópia profunda de objetos em Java** usando Reflection, recursão e uma anotação própria, `@NoCopy`, para escolher o que não deve ser copiado.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## Sobre

Projeto de estudo feito como avaliação. O desafio era copiar qualquer objeto sem escrever código de cópia em cada classe, respeitando regras definidas por anotação.

## Como funciona

`DeepCopy.copyObject(objeto)` cria uma nova instância da mesma classe e percorre os campos declarados:

| Tipo do campo | Como é copiado |
|---|---|
| Primitivos, `String`, `Integer`, `Boolean`, `Date` | valor atribuído direto |
| Coleções (`Collection`) | nova coleção do mesmo tipo com os mesmos elementos |
| Outros objetos | cópia recursiva com o próprio `copyObject` |
| Campo marcado com `@NoCopy` | ignorado (fica com o valor padrão) |
| Classe marcada com `@NoCopy` | nunca é copiada (o campo fica `null`) |

No exemplo de `Main`, um `User` tem um `Pet`, uma `House` (anotada com `@NoCopy`) e uma lista de tarefas. Depois da cópia, uma tarefa é adicionada só ao original, o que mostra que a lista do clone é independente. Os dois objetos são impressos e gravados em arquivo para comparação.

```java
public class User {
    public Integer id;
    public String username;
    @NoCopy
    public Boolean alive;   // não é copiado
    ...
}
```

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Java Reflection | `getDeclaredFields`, `setAccessible`, criação de instâncias e construtores por reflexão |
| Anotações personalizadas | `@NoCopy` com `@Retention(RUNTIME)`, lida em classes e campos |
| Generics | Assinatura `<T> T copyObject(T object)` na interface `Copy` |
| Recursão | Cópia de grafos de objetos aninhados |
| I/O | Gravação dos resultados com `BufferedWriter` |
| Maven | Build do projeto |

## Como executar

Abra o projeto em uma IDE com suporte a Maven e execute `org.example.Main`. O resultado aparece no console e em `src/main/java/org/example/assets/temp/user_and_userclone.def`.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
