<div align="center">

# Deep Copy by Reflection

[Português](README.md) | English

A generic **deep copy of Java objects** using Reflection, recursion and a custom `@NoCopy` annotation to choose what should not be copied.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## About

A study project built as a course assessment. The challenge was to copy any object without writing copy code in each class, following rules defined by an annotation.

## How it works

`DeepCopy.copyObject(object)` creates a new instance of the same class and walks its declared fields:

| Field type | How it is copied |
|---|---|
| Primitives, `String`, `Integer`, `Boolean`, `Date` | value assigned directly |
| Collections (`Collection`) | new collection of the same type with the same elements |
| Other objects | recursive copy with `copyObject` itself |
| Field annotated with `@NoCopy` | skipped (keeps its default value) |
| Class annotated with `@NoCopy` | never copied (the field stays `null`) |

In the `Main` example, a `User` has a `Pet`, a `House` (annotated with `@NoCopy`) and a task list. After copying, a task is added only to the original, which shows the clone's list is independent. Both objects are printed and written to a file for comparison.

```java
public class User {
    public Integer id;
    public String username;
    @NoCopy
    public Boolean alive;   // not copied
    ...
}
```

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Java Reflection | `getDeclaredFields`, `setAccessible`, creating instances and calling constructors reflectively |
| Custom annotations | `@NoCopy` with `@Retention(RUNTIME)`, read on classes and fields |
| Generics | `<T> T copyObject(T object)` signature in the `Copy` interface |
| Recursion | Copying nested object graphs |
| I/O | Writing results with `BufferedWriter` |
| Maven | Project build |

## Getting started

Open the project in an IDE with Maven support and run `org.example.Main`. The output shows in the console and in `src/main/java/org/example/assets/temp/user_and_userclone.def`.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
