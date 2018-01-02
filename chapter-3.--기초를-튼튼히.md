# 3.1 연산자 오버로딩?
연산자는 실제로 메서드다.
```
1+2
```

자바의 기본타입은 실제로 스칼라에서 일반적인 객체다. 이 말은 Float, Double, Int, Long, Short, Byte, Char, Boolean 타입에도 메서드가 있다는 의미이다.

따라서 위 수식은 `1.+(2)`와 같은의미이다.
```
연산자 우선순위로, 1 + 2 * 3과, 1.+(2)*3이 동일하게 동작하지 않는다.

1 + 2 * 3 = 7
1.+(2)*3 = 9


* 근데, 책에서는 1 다음에 띄어쓰기를 하면 된다는데, 안된다....;; 내 버전으 2.12.3
* 책에서는 1 toString도 된다고 했지만, 안된다. -language:postfixOps를 추가하라고 한다.

```

인자가 없는 메서드는 마침표 없이 호출할 수 있다. 이를 후위 표기법이라고 한다. 이 문법이 혼란스럽기 때문에 2.10은 선택적인 기능으로 만들었다.
(근데 내가 REPL에서 테스트 한 내용과 실제 동작 내용이 다름. 책에서는 `toString`만 입력하면 에러가 발생한다고 하는데, 나는 잘 된다.)


식별자에서 사용할 수 있는 문자


**문자**
모든 출력 가능한 아스키 값.
괄호문자(()[]{}), 구분자문자(`’'".;)는 제외된다.
\\u0020 ~ \\u007F 사이의 제외되는 문제 외에 모든 문자가 허용된다.

**예약어는 사용 불가**
[2.7](https://github.com/engal1991/scala-study/wiki/chapter-2.-입력은-조금만,-일은-더-많이#27-예약어) 에서 공부한 예약어들은 사용 불가

**일반식별자 - 글자, 숫자, $, _ 연산자의 조합**
일반 식별자는 문자나 밑줄로 시작하고, 그 뒤에 여러 글자나 숫자, 밑줄, 달러기호가 올 수 있다. 스칼라는 달러 기호르르 내부적으로 사용하려고 예약해두었다. 

밑줄은 다음 공백이 나타날때까지 모든 문자를 식별자의 일부분으로 사용하라고 컴파일러에게 알려준다.
`val xyz_++= = 1`의미는, xyz_++= 변수에 1을 저장하라는 의미이다.
`val xyz++= = 1`은 컴파일 실패한다.
xyz ++= 로 해석되기 때문.

**일반 식별자 - 연산자**
어떤 식별자가 연산자 문자로 시작하면, 그 식별자의 모든 나머지 문자도 연산자 문자로 시작해야한다.

**백틱 리터럴**
백틱 사이에 위치한 문자열을 식별자로 사용할 수 있다. 

**패턴 매칭 식별자**
소문자로 시작하는 토큰은 변수 식별자로
대문자로 시작하는 토큰은 상수 식별자로 취급한다.
case식의 아주 간결한 문법으로 인해 생기는 모호성을 해결하기 위한 규칙이다.

## 3.1.1 편의구문
메서드 이름을 유연하게 부여할 수 있으므로, 스칼라 자체를 확장한 것처럼 자연스럽게 느껴지는 라이브러리를 만들 수 있다.

# 3.2 빈 인자목록이 있는 메서드
인자가 없는 메서드에 대해 괄호를 생략할 수 있도록 유연성을 제공한다.

메서드가 아무 매개변수도 취하지 않는다면 괄호없이 정의할 수 있다. 호출 쪽에서는 이러한 메서드는 괄호 없이 호출해야한다.
반대로 괄호가 있다면 호출 쪽에서는 괄호를 넣거나 생략할 수 있다.

예를들어 `List.size`에는 괄호가 없다. 따라서 `List(1, 2, 3).size()`로 호출하면 에러가 발생한다. (에러 메시지 : Int does not take parameters)

java.lang.String.length는 `"hello".length`, `"hello".length()` 모두 사용할 수 있다.

이렇게 일관성이 없는 이유는, 스칼라는 정의와 사용이 일치하는 것을 선호하지만, 자바와의 상호 운용성을 위해서 둘 다 사용할 수 있게 하였다.

스칼라 관례상 부수효과와 인자가 없는 메서드는 괄호를 생략한다. 괄호가 있는 경우 부수효과가 있으니 주의하라는 의미를 포함하고있다.
`-Xlint` 옵션을 사용하면 부수효과가 있는 메서드를 사용할 때 경고 표기를 해준다. (SBT에서도 설정 가능)

```
def isEven(n: Int) = (n % 2) == 0

List(1, 2, 3, 4) filter isEven foreach println

// 출력값
2
4
```
위 문장을 축약하는 과정이다.
```
List(1, 2, 3, 4).filter((i: Int) => isEven(i)).forEach((i: Int) =>  println)
List(1, 2, 3, 4).filter(i => isEven(i)).forEach(i => println)
List(1, 2, 3, 4).filter(isEven).forEach(println)
List(1, 2, 3, 4) filter isEven foreach println
```
제일 축약된 형태가 간결하고 매끄러운 코드를 작성할 수 있다.

# 3.3 우선순위 규칙
1. 모든 글자
2. |
3. ^
4. &
5. < >
6. = !
7. :
8. + -
9. * / %
10. 다른 모든 특수 문자

```
2.0 * 4.0 / 3.0 * 5.0
(((2.0 * 4.0) / 3.0) * 5.0)

13.3333333333
```
우선순위에 따라서 두 결과는 같다.

왼쪽으로 결합하는 (left associative) 메서드를 연속적으로 호출하는 경우, 이들은 왼쪽에서 오른쪽 순서로 묶인다.
다만, 콜론으로 끝나는 경우에는 오른쪽에서 왼쪽 순서로 묶인다.

```
val list = List('b', 'c', 'd')
'a' :: list // list.::('a') 와 동일한 의미
```

# 3.4 도메인 특화 언어
DSL(domain specific language)는 특정 문제 영역을 위해 만들어진 언어로, 해당 개념을 간결하고 직관적으로 표현하는 것이 목표이다.
ex. SQL

```
import org.scalatest.{FunSpec, ShouldMatchers}

class NerdFinderSpec extends FunSpec, with ShouldWatchers {

  describe ("nerd finder")
    it ("identify nerd from a List") {
      val actors = List("apple", "banana", "cat")
      val finder = new NerdFinder(actors)
      finder.findNerds shouldEqual List("apple", "banana", "cat")
    }

}
```
20장에서 자세히 다루는걸로....

# 3.5 스칼라 if 문
표면적으로는 자바의 if 문과 비슷하다.

```
if (2 + 2 == 5) {
  println("5")
} else if (2 + 2 == 3) {
  println("3")
} else {
  println("!3 !5")
}
```

스칼라는 if문의 결과를 저장할 수 있다. (configFilePath)
단, 3항 연산자를 지원하지 않는다.
```
val configFile = new java.io.File("config.txt")

val configFilePath = if(configFile.exists()){
  configFile.getAbsolutePath()
} else {
  configFile.createNewFile()
  configFile.getAbsolutePath()
}
```

# 3.6 스칼라 for 내장
다른 제어구조 중 특히 스칼라에서 더 다양한 기능을 제공하는 것을 for 루프다. 스칼라에서는 이를 for 내장(comprehension) 또는 for 식 (expression)이라고 한다.

실제로 내장이라는 말은 함수형 프로그래밍에서 온 것이다. 하나 이상의 컬렉션을 순회하면서 찾아낸것을 이헤하고 새로운 무언가를 계산한다는 생각을 표현한 것이다. 이때 보통은 다른 컬렉션을 만들어낸다.

## 3.6.1 for 루프
```
val alphabet = List("a", "b", "c", "d", "e")

for (t <- alphabet) // 향상된 for문과 동일
  println(t)
```























