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

## 1.1.1 스칼라의 매력
JVM, 라이브러리, 생산성 도구를 활용하면서도 여전히 빅데이터, 동시성을 활용한 규모 확장성, 고가용성과 강건성을 제공하는 간결하지만 표현력 높은 문법을 제공하는 최신 기술의 언어를 즐길 수 있다.

## 1.1.2 자바8이 나왔지만 여전히 유용한 스칼라
자바 8에서는 람다라는 진정항 익명함수를 사용할 수 있다. 또한 인터페이스는 메서드 선언에 기본 구현을 추가할 수 있도록 확장되었다. 그로인해 스칼라의 트레이트처럼 유용한 혼합 합성을 사용할 수 있다. 

스칼라는 자바가 제공하는 것 보다 더 강력한 타입 추론을 제공한다. 패턴매칭, for 내장(comprehension)은 코드 크기와 타입 간의 결합을 크게 줄여준다.

# 1.2 스칼라 설치 (mac 기준)
- 자바 설치 (8 이상)
- SBT 설치
  - Homebrew 설치하기
    - /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  - brew install sbt@1
- scala 설치
  - https://scala-lang.org/download/ 에서 tar 압축 풀기
