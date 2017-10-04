# 1.1  왜 스칼라인가
- JVM과 자바스크립트 언어
  - 자바르크립트 포팅은 실험중. (scala.js)
- 정적타입
  - 타입표기 생략 가능
  - static typing vs dynamic typing (https://stackoverflow.com/questions/1517582/what-is-the-difference-between-statically-typed-and-dynamically-typed-languages)
```
A language is statically typed if the type of a variable is known at compile time. For some languages this means that you as the programmer must specify what type each variable is (e.g.: Java, C, C++); other languages offer some form of type inference, the capability of the type system to deduce the type of a variable (e.g.: OCaml, Haskell, Scala, Kotlin)

The main advantage here is that all kinds of checking can be done by the compiler, and therefore a lot of trivial bugs are caught at a very early stage.

A language is dynamically typed if the type is associated with run-time values, and not named variables/fields/etc. This means that you as a programmer can write a little quicker because you do not have to specify types every time (unless using a statically-typed language with type inference). Example: Perl, Ruby, Python

Most scripting languages have this feature as there is no compiler to do static type-checking anyway, but you may find yourself searching for a bug that is due to the interpreter misinterpreting the type of a variable. Luckily, scripts tend to be small so bugs have not so many places to hide.

Most dynamically typed languages do allow you to provide type information, but do not require it. One language that is currently being developed, Rascal, takes a hybrid approach allowing dynamic typing within functions but enforcing static typing for the function signature.
```
  - 다중 패러다임
    - 객체지향 프로그래밍
      - 혼합 합성(mixin composition)을 사용해서 타입을 깔끔하게 구현하는 트레이트(trait)로 자바 객체 모델을 보완
    - 함수형 프로그래밍
      - 동시성
      - 빅데이터
      - 코드의 정합성
        - 불변값(immutable)
        - 1급 함수(first class)
        - 부수 효과(side effect)
        - 고차 함수(higher order)
        - 함수 컬렉션
  - 복잡한 타입 시스템
    - 자바 타입 시스템을 다 유연한 제네릭스로 확장하고 코드 정확성을 높이기 위해 몇 가지 개선을 덧붙였다. 타입 추론을 사용하는 스칼라 코드는 종종 동적 타입 언어만큼이나 간결하다.
  - 간결하고 우아하며 유연한 문법
    - 도메인 특화 문법(DSL, Domain Specific Language)를 만들거나, 원래 스칼라 문법인 것 같은 API를 제공할 수 있다.
  - 규모 확장성
    - 작은 인터프리터방식부터 대규모 복잡한 애플리케이션까지 작성할 수 있다.
      - 트레이트를 사용한 혼합합성
      - 추상 타입 멤버 (abstract type member)
      - 제네릭스
      - 내포 클래스
      - 명시적 자기 타입 지정 