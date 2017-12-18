# 2.1 세미콜론
스칼라는 한 줄의 끝에서 식을 다음 줄로 계속 이어가야한다고 추론하지 않는 경우, 줄 끝을 식의 끝으로 취급한다.
등호, 중괄호, 쉼표, 마침표로 끝나는 경우 다음 줄에 이어지는 코드가 더 있다고 간주한다.
```
def equalSign(s: String) = // 등호로 끝났으니 이어진다고 간주
    println("equalSign: " + s)

def equalSign2(s: String) = { // 중괄호로 끝났으니 이어진다고 간주
    println("equalSign2: " + s)
}


def commas(s1: String,  // 쉼표로 끝났으니 이어진다고 간주
           s2: String) = Console.  // 마침표로 끝났으니 이어진다고 간주
    println("comma: " + s1 + 
            ", " + s2)
```

반대로, 한 줄에 여러 식을 넣을 때는 세미콜론으로 구분할 수 있다.

# 2.2 변수 정의
스칼라에서 변수가 불변(읽기전용)인지 아닌지 선언 시 지정할 수 있다.
변경 불가능한 변수는 `val`이라는 키워드로 선언한다. (이를 값 객체라고 한다.)
```
val array:Array[String] = new Array(5)
```
위 코드에서, array라는 참조는 다른 Array를 가리키도록 재할당 될 수 없다. 하지만 배열의 원소는 다음과 같이 변경할 수 있다.
```
array(0) = "Hello World!"
```
val은 선언 시 반드시 초기화 해줘야한다.

이와 비슷하게 var라는 키워드로 선언할 수 있다. val과 마찬가지로 선언 시 초기화가 필요하다.
```
var stockPrice:Double  = 100.0
stockPrice = 200.0
```
위 예제에서, stockPrice 자체 값을 바꿨다. 하지만 stockPrice가 가리키는 `객체`를 변경할 수 없다. (Double이 불변이기 때문)

자바에서 기본 타입이라고 부르는 char, byte, short, int, long, float, double, boolean은 근본적으로 객체와 다르다. 원래 값만 존재한다. 스칼라에서는 이런 타입도 참조 타입과 마찬가지로 실제로 메서드가 있는 객체다.

```
class Person(val name: String, var age: Int)

val p = new Person("Dean Wampler", 29)
p.name
p.age

p.name = "Buck Trends" // Error!!!!
p.age = 30
```

```
val, var모두 어떤 참조가 다른 객체를 참조할 수 있는지 여부만 지정한다. 참조가 가리키는 대상 객체의 내부 상태를 변경할 수 있는지 여부는 지정하지 않는다.
```

# 2.3 범위
때로 어떤 시작 값부터 마지막 값에 이르는 수열이 필요한 경우가 있다. Range 리터럴로 범위를 생성하는 방법을 보여준다.
```
1 to 10                                    // 1 ~ 10
1 until 10                                 // 1 ~ 9
1 to 10 by 3                               // 1, 4, 7, 10
10 to 1 by -3                              // 10, 7, 4, 1
1L to 10L by 3                             // 1L, 4L, 7L, 10L
1.1f to 10.3f by 3.1f                      // 1.1f, 4.2f, 7.3f
1.1 to 10.3 by 3.1                         // 1.1, 4.2, 7.3
'a' to 'g'                                 // a, b, c, d, e, f, g
BigInt(1) to BigInt(10) by 3               // 1, 4, 7, 10
BigDecimal(1.1) to BigDecimal(10.3) by 3.1 // 1.1 , 4.2 , 7.3
```

# 2.4 부분 함수 (Partitial Function)
부분 함수에서의 부분이란 말은 함수가 모든 가능한 입력에 대해 결과를 정의하지 않는다는 뜻이다. 지정한 케이스 절에서 어느 하나와 일치하는 입력에 대해서만 결과를 정의한다.

부분 함수 안에는 케이스 절만 들어갈 수 있고, 반드시 전체를 중괄호로 묶어야 한다. 반면 `일반적 함수`리터럴은 중괄호 뿐 아니라 괄호로도 본문식을 묶을 수 있다.

케이스 절의 하나와 일치하지 않는 값이 부분 함수의 인자로 들어오면 `MatchError` 실행 시점 에러가 발생한다.
위 에러를 방지하기 위해서는 `isDefinedAt`이라는 메서드를 통해서 확인할 수 있다.

`pf1 orElse pf2 orElse pf3 orElse ...`등과 같이 Partitial Function을 여러개 연쇄호출 할 수 있다.

```
val pf1: PartitialFunction[Any, String] = {case s: String => "YES"} // 문자열과만 일치하는 부분함수
val pf2: PartitialFunction[Any, String] = {case d: Double => "YES"} // 더블과만 일치하는 부분함수

val pf = pf1 orElse pf2 // 문자열, 더블 모두에 일치하는 새 부분함수를 만듦

def tryPF(x: Any, f: PartitialFunction[Any, String]): String =
    try {
        f(x).toString
    } catch {
        case _ : MatchError => "ERROR!!"
    }

def d(x: Any, f: PartitialFunction[Any, String]) = 
    f.isDefinedAt(x).toString

List("str", 3.14, 10).foreach(x => {

    println(d(x, pf1))
    println(tryPF(x, pf1))

    println(d(x, pf2))
    println(tryPF(x, pf2))

    println(d(x, pf))
    println(tryPF(x, pf))

})
```

# 2.5 메서드 선언
## 2.5.1 메서드의 기본 인자와 이름 붙은 인자
```
case class Point(x: Double = 0.0, y: Double = 0.0) { // 기본 초기값으 지정한 Point 정의
    def shift(deltax: Double = 0.0, deltay: Double = 0.0) = // 기존 Point로부터 x, y좌표를 변경한 새 Point를 생성한다.
        copy (x + deltax, y + deltay) // copy : 클래스에 자동으로 생기는 메서드
}
```

참고) copy메서드의 활용
케이스 클래스의 기존 인스턴스를 복사하면서 일부 필드를 변경해서 새로운 객체를 만들 수 있다. 이 기능은 케이스 클래스가 많은 경우 유용한다.
```
val p1 = new Point(x = 3.3, y = 4.4)
val p2 = p1.copyt(y = 6.6) // p1을 복사하면스 y값을 6.6으로 변경한다.
```

이름붙은 인자를 사용하면 가독성이 증가한다. ==> 인자가 많은 경우 버그를 방지할 수 있다. (물론 인자가 많지 않게 방지하는 것이 좋다.)

## 2.5.2 인자 목록이 여러개 있는 메서드
```
abstract class Shape() {

    /**
     *  두 인자 목록을 받는다.
     * 한 인자 목록은 그림을 그릴 때 x, y축 방향으로 이동시킬 오프셋 길이고
     * 나머지 인자 목록은 앞에서 봤던 함수 인자다.
     */
    def draw(offset : Point = Point(0.0, 0.0))(f: String => Unit): Unit = {
        f(s"draw(offset = $offset), ${this.toString}")
    }


}

case class Circle(center: Point, radius: Double) extends Shape
case class Rectangle(lowerLeft: Point, height: Double, width: Double) extends Shape
```
인자 목록을 둘 이상 사용할 수 있도록 허용해야하는 이유는 무엇일까?
```
s.draw(Point(1.0, 2.0))(str => println(s"ShapeDrawingActor: $str"))

==>

s.draw(Point(1.0, 2.0)){
    str => println(s"ShapeDrawingActor: $str")
}
```
위와 같이 if, for, 메서드 본문 등의 기본 언어 구성 요소에서 사용해온 전형적인 코드 블록과 비슷해보인다. 
따라서 함수 리터럴이 더 길어질수록 (...) 대신 {...} 를 사용하는 이런 익숙한 'syntactic sugar'가 더 보기 좋다.

```
// offset의 기본값을 사용하는 경우라도 첫 인자 목록의 괄호가 필요하다.
s.draw() {
    str => println(s"ShapeDrawingActor: $str")
}

// 자바처럼 draw메서드가 한 인자 목록 안에서 두 인자를 받게하려면 다음과 같이 하면 된다.
s.draw(Point(1.0, 2.0),
    str => println(s"ShapeDrawingActor: $str")
)

// offset의 기본값을 사용하기 위해서는 함수 인자에 이름을 지정해야한다.
s.draw(f = str => println(s"ShapeDrawingActor: $str"))


```

```
def m1[A](a: A, f: A => String) = f(a)
def m2[A](a: A)(f: A => String) = f(a)

m1(100, i => s"$i + $1") // ERROR!! missing parameter type
m2(100, i => s"$i + $1")
```
마지막 인자 목록을 암시적 인자를 위해 사용할 수 있다. 

## 2.5.3 Future 맛보기
scala.concurrent.Future API는 암시적 인자를 활용해서 코드에 필요한 준비 코드를 줄인다. 
Future API는 스칼라가 제공하는 동시성 도구이다.
```
import scala.concurrent.Future
// 동시 연산을 어떻게 실행할 지 설정한다.
import scala.concurrent.ExcutionContext.Implicts.global

def sleep(millis: Long) : {
    Thread.sleep(millis)
}

def doWork(index: Int) = {
    sleep((math.random * 1000).Long)
    index
}

(1 to 5) foreach { index =>
    // Future.apply에 작업할 내용을 표현하는 익명 함수를 전달하는 factory method.
    val future = Future {
        doWork(index)
    }

    // callback함수 등록. PartialFunction이다.
    // 성공 시 callback등록
    future onSuccess {
        case answer: Int => println(s"Success!! result is $answer")
    }

    // 실패 시 callback등록
    future onFail {
        case th : Throwable => println(s"Failure!! result is $th")
    }
}

sleep(1000)
println("Finish!!")
```
Future 구현 내용
```

apply[T](body: => T)(implicit executor: EexcutionContext): Future[T]

def onSuccess[U](pf: PartialFunction[T, U])(implicit executor: ExecutionContext)
def onFail[T](pf: PartialFunction[T, U])(implicit executor: ExecutionContext)

```

implicit 키워드가 선언되어있으면 인자를 컴파일러가 세팅해준다.

- Rule
  - implicit키워드가 선언되어있고
  - 현재 영역에서 볼 수 있는 객체일 경우


import한 scala.concurrent.ExecutionContext.Implits.global가 ExecutorContext이고, 현재 영역에서 볼 수 있고, implicit 키워드가 선언되어 있으니, ExecutorContext를 지정하지 않아도 컴파일러가 자동으로 세팅해준다.

## 2.5.4 내포된 메서드 정의와 재귀
메서드 정의도 내포(nest)될 수 있다. 길이가 긴 메서드의 본문을 여러 작은 메서드로 분리할 때 유용하다. 단, 내포된 메서드는 외부에서 보이지 않는다.

```
def factorial(i: Int): Long = { // fact메서드 리턴타입으로 리턴 타입 지정할 필요 없음
    def fact(i: Int, accummulator: Long): Long = { // 리턴 타입은 꼭 필요. 
        if (i <= 1) {
            accummulator
        } else {
            fact(i - 1, i * accummulator)
        }
    }

    fact(i, 1)
}



(0 to 5) foreach(i => println(factorial(i)))
```
fact메서드는 오직 factorial안에서만 사용할 수 있다.

참고) 재귀에 대한 최적화
jvm과 다른 여러 언어는 재귀를 일반 loop로 변환하는 꼬리 재귀 최적화(tail-call optimization)를 수행하지 않는다.
재귀는 함수형 프로그래밍의 전형적인 특징이며, 여러 알고리즘을 우아하게 구현할 수 있는강력한 도구이기 때문에, 스칼라 컴파일러는 약간의 제약이 있는 꼬리 재귀 최적화를 직접 수행한다. (하지만 트래펄린 호출이라 불리는 a() -> b() -> a() -> b() ...)는 처리하지 않는다)

꼬리재귀를 제대로 작성했는지 확인하기 위해서는 `@tailrec` 어노테이션을 추가해주면 된다.
```
@tailrec
def fibonaci(i: Int): Long = {
    if (i <= 1) lL
    else fibonaci(i - 2) + fibonaci(i - 1) // 자기 자신 호출하고 끝나지 않는다. 꼬리 재귀가 아니다. @tailrec가 선언되어있으므로 에러가 발생한다.
}
```

내포함수는 바로 바깥쪽 함수에 전달된 인자를 포함해서 영역 아닌 모든 것을 볼 수 있다.
```
def countTo(n : Int) : Unit = {

    def count(i : Int) : Unit = {
        if (i <= n) { println(i); count(i + 1) } // outer메서드의 파라미터를 참조할 수 있다.
    }
    count(1)

}
```

# 2.6 타입 정보 추론하기
```
val intToStringMap: HashMap[Integer, String] = new HashMap
val intToStringMap2 = new HashMap[Integer, String]
```

**언제 명시적으로 타입을 표기해야하는가?**
- 변경 가능한 var나 변경 불가능한 val 선언에서 값을 대입하지 않는 경우
  - ex) `val book: String`, `val count: Int`와 같이 클래스 안에서 추상값을 선언하는 경우
- 모든 메서드의 매개변수
  - ex) def method1(i: Int, s: String) = {....}
- 다음과 같은 메서드 반환 타입의 경우
  - 메서드 안에서 return을 명시적으로 호출하는 경우
    - 메서드의 맨 마지막에서 호출된다고 해도 반환 타입을 명시해야 함
  - 매서드가 재귀적인 경우
  - 오버로딩한 둘 이상의 메서드가 있고, 그 중 한 메서드가 다른 메서드를 호출하는 경우에, 호출하는 메서드(calling method)에는 반환 타입을 표기해야 함.
  - 컴파일러가 추론한 타입이 여러분의 의도보다 더 일반적인 경우
    - ex) Any

오버로딩의 예
```
object StringUtilV1 {
    def joiner(str: String*): String = str.mkString("-")
    def joiner(strs: List[String]) = joiner(strs: _*) // ERROR!!!
} 

println(StringUtilV1.joiner(List("Hello", "world!")))
```

joiner(List)가 joiner(String*)를 호출했고, 따라서 joiner(List)에 반환 타입을 명시해야한다.
```
object StringUtilV1 {
    def joiner(str: String*): String = str.mkString("-")
    def joiner(strs: List[String]): String = joiner(strs: _*) // 반환 타입을 명시하여 에러 해결.
} 

```

참고)
String다으의 `*`은 인자의 가변인자를 의미한다. 가변인자는 항상 맨 마지막에 위치해야하며 가면 인자는 오직 하나만 허용된다.
단, List 타입의 인자는 받을 수 없다.
strs:_*는 컴파일러에 주는 힌트로, strs라는 리스트를 가변딘자 목록(*)으로 다루되, 타입은 알 수 없지만 추론 가능한 타입(:_)을 사용하라는 뜻이다.
  - str: String* 라고 쓰지 않아도 String 타입을 추론한다
    - 따라서 두 번째 메서드는 필요 없다. 

```
def makeList(strings: String*) = { // 경우에 따라 List[Int]가, List[String]이 리턴되므로 공통인 List[Any]가 리턴된다.
    if (strings.length == 0) {
        List[0] // List[Int]를 반환하게된다.
    } else {
        strings.toList
    }
}

var list:List[String] = makeList() // ERROR!!! List(0)타입이 List[String]이 아니기 때문에
```


```
def double(i: Int) {i * 2} // =을 빠뜨려서 여기서는 리턴형이 Unit이다. =을 빼먹었기 때문에 컴파일러는 프로시저를 선언했다고 간주. (2.11부터 deprecated됨)
println(double(2)) // 아무것도 출력되지 않는다.

def modifyDouble(i: Int) = {i * 2}
println(double(2)) // 이제는 4가 리턴된다.
```

# 2.7 예약어
| 예약어 | 설명 |
|------|------|
| abstract | 선언을 추상 선언으로 만든다. |
| case | 매치 식에서 케이스 절을 시작한다. '케이스 클래스'를 정의한다. |
| catch | 던져진 예외를 처리하는 절을 시작한다. |
| class | 클래스 선언을 시작한다. |
| def | 메서드 선언을 시작한다. |
| do | do...while 루프를 시작한다. |
| else | if문의 else 절을 시작한다. |
| extends | 선언 중인 클래스나 트레이트의 부모 타입으로 extends 다음에 오는 클래스다 트레이트를 지정한다. |
| false | boolean타입의 거짓 값이다. |
| final | 클래스나 트레이트에 적용하면 더이상의 상속을 금지한다. 멤버에 적용하면 상속 클래스나 트레이트에서 오버라이딩하지 못하도록 방지한다. |
| finally | finally와 짝지어진 try 절이 실행된 다음에 예외 발생 여부와 관계없이 finally절을 실행한다. |
| for | for 내장(루프)을 시작한다. |
| forSome | 사용할 수 있는 구체적인 타입을 제한하기 위한 `존재타입` 선언에 사용한다. |
| if | if문을 시작한다. |
| implicit | 메서드나 값을 암시 타입 변환이나 암시값 검색 대상으로 지정한다. 어떤 메서드의 매개변수에 지정하면, 그 메서드를 호출하는 지점의 영역 내에서 타입이 호환되는 대체 객체를 찾을 수 이는 경우 그 매개변수를 생략 가능하도록 만든다. |
| import | 현재 영역에 하나 이상의 타입이나 타입의 멤버들을 가져온다. |
| lazy | val의 계산을 늦춘다. |
| match | 패턴 매치 문을 시작한다. |
| new | 클래스의 새 인스턴스를 만든다. |
| null | 값을 아직 대입하지 않은 참조 변수의 값이다. |
| object | 싱글턴 선언을 시작한다. 싱글턴은 오직 한 인스턴스만 있는 클래스다. |
| overried | 어떤 타입의 구체적 멤버를 오버라이딩한다. 원래 멤버가 final이 아닌 경우에만 가능하다.|
| package | 패키지 영역 선언을 시작한다. |
| private | 선언의 가시성을 제한한다. |
| protected | 선언의 가시성을 제한한다. |
| ~~requires~~ | 사용 중단 안내됨. 셀프 타입에 사용했다. |
| return | 함수로부터 호출자 쪽으로 제어를 돌려준다. |
| sealed | 부모 타입에 적용한다. 그 타입의 모든 파생 타입이 같은 소스 라일에 선언되어야 한다. |
| super | this와 비슷하나. 부모 타입을 지정한다. |
| this | 객체가 자기 자신을 참조할 때 사용한다. 보조 생성자 메서드의 이름이다. |
| throw | 예외를 던진다. |
| trait | 기존 크랠스의 인스턴스에 상태나 동작을 새로 추가하는 믹스인모듈이다. 또한 자바 인터페이스처럼 메서드를 선언하되 정의는 하고싶지 않은 경우에도 사용한다. |
| try | 예외를 던잘 수도 있는 블럭을 지정한다. |
| true | Boolean 타입의 참 값이다. |
| type | 타입 정의를 시작한다. |
| val | 읽기 전용 변수 선언을 시작한다. |
| var | 읽고 쓸 수 있는 변수 선언을 시작한다. |
| while | while 루프를 시작한다. |
| with | 선언 중인 클래스나 인스턴스화하는 객체에 with문 뒤에 오는 트레이트를 포함시킨다. |
| yield | for 내장에서 원소를 반환해서 시퀀스에 넣는다. |
| - | 임포트 문이나 함수 리터럴 등에 사용하는 위치 표시자다. |
| : | 식별자와 타입 표기 사이에 들어가는 구분자다. |
| = | 대입 연산자다. |
| => | 함수 리터럴에서 인자 목록과 함수 본문을 구분하기 위해 사용한다. |
| <- | for 내장에서 제네레이터 식에 사용한다. |
| <: | 매개변수화한 타입이나 추상 타입에서 허용하는 타입을 제한하기 위해 사용한다. |
| <% | 매개변수화한 타입이나 추상 타입에서 '뷰 바운드'를 선언하기 위해 사용한다. |
| >: | 매개변수화한 타입이나 추상 타입에서 허용하는 타입을 제한하기 위해 사용한다. |
| # | 타입 프로젝션에 사용한다. |
| @ | 애노테이션을 표시한다. |
| ⇒ | (\u21D2) => 와 같다. |
| → | (\u2192) -> 와 같다. |
| ← | (\u2190) <- 와 같다. |

참고) break, continue 키워드가 없다. 스칼라에는 이런 제어 키워드가 없다. 대신 스칼라에서는 실수를 저지를 여지가 적고 간결한 함수형 프로그래밍의 표현 방식을 따를 것을 권장한다.

참고) java.util.Scanner.match 등 자바 일부 메서드도 키워드이다. 컴파일 오류를 피하기 위해서 백틱(`)으로 감싸야한다. ex) java.util.Scanner.`match`

# 2.8 리터럴 값
## 2.8.1 정수 리터럴
| 종류 | 형식 | 예 | 
| --- | --- | --|
| 10진수 | 0또는 0이 아닌 숫자 다음에 0개 또는 그 이상의 숫자(0-9)가 위치함 | 0.1, 321 |
| 16진수 | 0x다음에 1개 이상의 16진 숫자(0-9, A-F)가 위치함 | 0xff, 0x1a3b |
| ~~8진수~~ | 0다음에 두1개 이상의 8진 숫자(0-7)가 위치함 | 013, 077 |

`-`를 앞에 붙여서 음수 표시를 할 수 있다.
Long 리터럴의 경우 L/l을 뒤에 붙여 표시하 수 있다.

| 대상 타입 | 최소갑(포함) | 최대값 (포함) |    
| ------- | --------- | ---------- |
| Long | -2^63 | 2^63 - 1 |
| Int  | -2^31 | 2^31 - 1 |
| Short | -2^15 | 2^15 - 1 |
| Char | 0 | 2^16 - 1 |
| Byte | -2^7 | 2^7 - 1 |

범위가 넘어가면 overflow가 아닌, 에러가 발생한다.

## 2.8.2 부동소수점 리터럴
F/f로 끝나면 Float, 아니면 Double로 간주한다. (D/d로 끝나도 Double로 간주한다.)
또한 e로 지수를 표현할 수 있다.
```
.14
3.14
3.14f
3.14d
3e5
3.14e+5
3.14e-5
3. // 2.10에서는 지원했지만, 다음에 오는 내용이 메서드인지 구분하기 어려워 2.11에서는 fadeout되었다.

```

## 2.8.3 불린 리터럴
```
val b1 = true
val b2 = false
```

## 2.8.4 문자 리터럴
```
'A'
'\u0041'
'\n'
```

## 2.8.5 문자열 리터럴
일반 문자열
```
"Hello world"
```
multiline 문자열
```
"""안녕. 내 이름은 "이신영"이란다.
반가와요
\t\t 이스케이프 문자는 동작하지 않아요. 있는 그대로 출력한답니다.
"""
```
위치를 맞추느라 입력했던 공백이 실제 출력에 나오지 않는 경우, `String.stripMargin` 메서드로 해결할 수 있다.
`|`가 줄의 처음에 나오는 경우, `|`를 포함하여 공백을 모두 제거해준다.
공백을 추가하고 싶다면 `|` 뒤에 추가한다.
```
def hello(name: String) = s"""Welcome!
 Hello! $name!
 * (Gratutius star!!)
 |We're  glad to you're here
 | Have some extra white space.""".stripMargin


hello("LSY");

출력 결과 >> 

Welcome!
 Hello! LSY!
 * (Gratutius star!!)
We're  glad to you're here
 Have some extra white space.
```

`stripMargin`의 `|` 대신 다른 문자를 사용하고 싶다면, `stripPrefix`, `stripPostfix`를 사용하면 된다.
```
def goodbye(name: String) = 
 s"""xxxGoodbye, ${name}yyy
 xxxCome again!yyy""".stripPrefix("xxx").stripPostfix("yyy")

goodbye("LSY")

출력 결과 >> 

Goodbye LSYyyy
 xxxCome again!

```

## 2.8.6 심벌 리터럴
심벌은 인턴한-interned(같은 심벌 값을 모두 동일한 객체로 표현하는 방식) 문자열인데, 이는 같은 '이름'의 두 심벌이 실제로 같은 메모리의 같은 객체를 참조한다는 뜻이다.

심벌 리터럴은 작은따옴표 다음에 하나 이상의 숫자, 문자 또는 언더바(_)가 온다. (단, 숫자는 맨 처음에 위치할 수 없다.)

`'id`라는 심벌은, `scala.Symbol("id")`와 동일한 의미이다. 공백을 포함한 심벌을 생서하고 싶다면 `Symbol(" with white space ")`와 같이 Symbol.apply를 이용해야 한다.

## 2.8.7 함수 리터럴
앞에서 본것처럼, `(i:Int, s: String) => s+i` 는 `Function2[Int, String, String]`타입의 함수 리터럴이다.

함수 타입을 선언할 때에도 리터럴을 이용할 수 있다.
```
val f1:(Int, String) => String        = (i, s) => s+i
var f2:Function2(Int, String, String) = (i, s) => s+i
```

## 2.8.8 튜플 리터럴
메서드에서 두개 이상의 값을 반환하고 싶을때가 있다. 
스칼라에는 N개의 원소를 묶어주는 `TupleN` 클래스가 있다.(1 <= N <= 22) 
튜플 인스턴스는 변경이 불가능한 1급 계층값이다.  따라서 변수에 대입하거나, 값으로 전달하거나, 메서드에서 반환할 수 있다.

```
var t1:(Int, String)       = (1, "two")
var t2:Tuple2(Int, String) = (1, "two")
```

```
var t = ("Hello", 1, 2.3)              // 원소가 3개인 Tuple을 생성한다.
println("Print the whole tuple" + t)
println("Print the first item" + t._1) // Tuple에서 첫 번째 항목을 가져온다. (1부터 시작한다.)
println("Print the second item" + t._2)
println("Print the third item" + t._3)

var (t1, t2, t3) = ("World", "!", 0x22)
println(t1 + ", " + t2 + ", " + t3)


var (t4, t5, t6) = Tuple3("World", "!", 0x22) // Tuple3 '팩토리' 메서드를 이용하여 튜플을 생성한다.
println(t4 + ", " + t5 + ", " + t6)
```

쌍(pair)라고 불리는 원소가 2개인 투플을 정의하는 방법은 여러가지가 있다.
괄호로 묶는 방법 외에도 화살표 연산자를 이용하거나, 팩토리를 이용할 수 있다.
```
(1, one)
1 -> "one"
1 → "one"
Tuple2(1, "one")
```

# 2.9 Option, Some, None: null 사용 피하기
null로 인해 NPE문제를 만날 수 있다.
이를 피하기 위해 스칼라에서는 `Option`이라는 추상 클래스를 제공한다.
서브클래스로는 다음 값이 있다.
- Some : 값이 있는 상황
- None : 값이 없는 상황

```
val stateCapital = Map(
"미국" -> "워싱턴"
, "한국" -> "서울"
)

println("미국의 수도 : " + stateCapital.get("미국")) // get 결과는 Some("워싱턴")
println("한국의 수도 : " + stateCapital.get("한국"))
println("아몰랑의 수도 : " + stateCapital.get("아몰랑"))

println("미국의 수도 : " + stateCapital.get("미국").get)
println("한국의 수도 : " + stateCapital.get("한국").getOrElse("Oops!!"))
println("아몰랑의 수도 : " + stateCapital.get("아몰랑").getOrElse("Oops2!!"))

stateCapital.get("아몰랑").get // NoSuchElementException 발생

출력 결과 >>>

미국의 수도 : 워싱턴
한국의 수도 : 서울
아몰랑의 수도 : None

미국의 수도 : 워싱턴
한국의 수도 : 서울
아몰랑의 수도 : Oops2!!


```

Map.get메서드는 Option[T]를 반환한다. 따라서 값이 있는지 확인하는 절차를 생략할 수 없다.(강제했다..?)


# 2.10 봉인된 클래스 계층
사용자가 자신만의 서브클래스를 만들지 못하도록 하기 위해서, `sealed` 키워드를 제공한다.
Option 클래스는 다음과 같이 정의되어있다.
```
sealed abstract Option[+A] {}
```

sealed 키워드는 모든 서브클래스가 한 파일에 선언되어야한다.

그 외에 사용자가 서브타입을 만들지 못하도록 하기 위해서 `final`로 정의할 수도 있다.


2.11 파일과 이름 공간으로 코드 구조화하기
스칼라는 이름공간(namespace)에 package를 사용하는 개념을 도입했지만, 좀 많은 유연성을 제공한다.
- 파일 이름은 타입 이름과 동일할 필요가 없고,
- 패키지 구조는 디렉토리 구조와 동일할 필요가 없다.
==> 물리적 위치와 무관한게 package를 정의할 수 있다.

```
// src/main/scala/a/b/c/package/test.scala
package com.example.scala

class MyClass {
}

```

스칼라는 패키지 영역을 구분하기 위해서 블록 구조의 구문을 사용하도록 지원한다. 
```
package com {
  package exmple {
    package pkg1 {
      class Class1 { def m = "m1" }
      class Class2 { def m = "m2" }
    }

    package pkg2 {
      class Class3 { def m = "m3"; def makeClass1 = { new pkg1.Class1 } } // 다른 패키지의 클래스는 이렇게 접근하고
      class Class4 { def m = "m4"; def makeClass2 = { new pkg1.Class2 } }
    }

    package pkg3.pkg4.pkg5 { // 이렇게도 선언할 수 있고
      class Class5 { def m = "m5" }
      class Class6 { def m = "m6" }
    }
  }
}


```

별도의 패키지 문을 사용해야하는 경우가 있다.
```
package com.example // example에 있는 모든 패키지 수준의 선언을 영역으로 가져온다.
package mypkg // mypkg에 있는 모든 패키지 수준의 선언을 영역으로 가져온다.

class MyClass {
}
```
현재 영역으로 가져오고 싶은 여러 부모 패키지에 있는 타입 등의 패키지 수준의 선언이 있다면, 각각에 대해 별도의 패키지 문을 선언해야한다.

자바의 관례를 따라 최상위 패키지는 scala이다.

패키지 선언은 유연하긴 하지만, 클래스나 객체 안에서는 생성할 수 없다.


# 2.12 타입과 멤버 임포트 하기
패키지 안에 있는 선언을 사용하기 위해서는 그 선언을 임포트 해야한다. 임포트 하는 다양한 방법이 있다.
```
import java.awt._
import java.io.File
import java.io.File._
import java.util.{Map, HashMap}
```
1. _를 *로 사용할 수 있다. 특정 패키지 안의 모든 타입을 임포트 할 수 있다. (*이 메서드 이름이 될 수 있기 때문에, _로 사용함)
2. 개별 스칼라나 자바 타입을 임포트 할 수 있다.
3. java.io.File에서 모든 정적 메서드와 필드를 임포트한다. 자바에서의 `static import java.io.File.*;`과 동일하다. 
4. 선택 임포트 문

임포트 문은 아무데나 위치할 수 있다. 따라서 임포트한 타입이나 메서드의 가시 영역을 정확히 필요한 곳으로만 한정할 수 있다.
임포트하면서 타입의 이름을 바꿀 수 있고, 원치 않는 타입이 보이지 않도록 막을 수 있다.
```
def stuffWithBigInteger() = {

  import java.math.BigInteger. {
    ONE => _, // 더 이상 보이지 않으므로, 사용할 수 없다.
    TEN,
    ZERO => JAVAZERO // 별명 부여
  }

  println("ONE" + ONE) // ONE은 정의되지 않은 상태!
  println("TEN" + TEN)
  println("ZERO" + JAVAZERO)
}

```

## 2.12.1 임포트는 상대적적이다.
```
import scala.collestion.mutable._
import collection.immutable._ // scala는 항상 임포트 된다!
import _root_.scala.collection.parallel._ // 실제 최상위 패키지로부터의 전체 경로이다.
```

## 2.12.2 패키지 객체
json 이라는 최상위 패키지와 JSON이라는 클래스 안에 있는 정적 API 접근 메서드를 통해 사용하 수 있는 가상의 JSON 구문분석 라이브러리를 생각해보자.
```
static import com.example.json.JSON.*;
```

스칼라에서는 적어도 static 키워드는 제거할 수 있다. 하지만 권장하진 않는다. 이 임포트 문 하나로 API 사용자가 필요한 모든 타입과 메서드, 값을 노출시키기 때문이다.
```
import com.example.json._
```

스칼라는 패키지의 최상위 영역에 존재하는 특별한 객체는 *패키지 객체*를 제공한다.
```
// src/com/example/json/packge.scala (1)

package com.example (2)

package object json { (3)

  class JSONObject {...} (4)
  
  def fromString(string:String): JSONObject = {...}

}
```
1. 파일 이름은 관례적으로 package.scala이고, 파일 경로는 com.example.json 이다.
2. 부모 패키지 영역을 선언한다.
3. package 키워드를 사용하고, 그 뒤에 객체 이름을 넣는다.
4. 사용자에게 노출 할 멤버를 적절히 정의한다.

# 2.13 추상 타입과 매개벼수화한 타입
자바의 제네릭과 매우 비슷하다.
스칼라에서는 *<*, *>*를 메서드 이름에 사용할 수 있기 때문에, 대괄호를 사용한다.

다음은 문자열 리스트를 선언하는 방법이다.
```
val strings: List[String] = List("a", "b", "c");
```
List[A]와 같은 컬렉션으 경우 타입 매개변수 A에 거의 모든 타입을 끼워넣을 수 있으므로, 이런 기능을 *매개변수 다형성*이라고 한다. List 메서드의 매개변수화한 구현을 모든 A 타이의 인스턴스와 함께 사용할 수 있기때문이다.

타입 시그니처에서 `sealed abstract class List[+A]` 와 같은 선언을 볼 수 있을것이다.

A앞에 있는 +는 타입 B가 타입 A의 서브타입인 경우, List[B]도 List[A]의 서브타입이라는 뜻이다. 이런 경우를 *공변성 타입지정(convariant typing)*이라고 한다.
어떤 함수 f(list: List[Any])가 있다면, List[String]을 넘겨도 잘 동작해야한다.

만약 타입 매개변수 앞에 -가 있으면 관계가 정반대로 바뀐다.
선언이 Foo[-A]인 경우, A의 서브타입인 B에 대하여 Foo[B]는 Foo[A]의 슈퍼타입이다. 이런 경우를 *반공변성 타입지정(contravariant typing)*이라고 한다.

스칼라는 추상타입이라는 다른 타입 추상화 방식도 지원한다. 

```
import jaga.io._

abstract class BulkReader {
  /*
   * 추상 멤버 정의
   */
  type In
  val source: In
  def read: String // 원본을 읽어서 String으로 반환한다.
}

class StringBulkReader(val source: String) extends BulkReader {
  type In: String
  def read: String = source
}

class FileBulkReader(val source: File) extends BulkReader {
  type In = File;
  def read: String = {
    val in = new BufferedInputStream(new FileInputStream(source))
    val numBytes = in.available()
    val bytes = new Array[Byte](numBytes)
    in.read(bytes, 0, numBytes)
    new String(bytes)
  }

}

println(new StringBulkReader("Hello Scala!").read)
println(new FileBulkReader(new File("path")).read)

```

type 필드는 매개변수화한 타입의 타입 매개변수와 비슷하게 작동한다. 다음과 같이 변환할 수 있다.
```
abstract class BulkReader[In] {
  val source: In
}

class StringBulkReader(val source: String) extends BulkReader[String] {...}
class FileBulkReader(val source: File) extends BulkReader[File] {...}
```

매개변수화한 타입 대신 타입 멤버를 사용하는 것의 이점은 무엇일까?
타입 매개변수가 매개변수화한 타입과 관계가 없는 경우에 가장 잘 들어맞는다.
타입 멤버는 그 멤버를 둘러싼 타입과 함께 진화하는 경우에 가장 잘 들어맞는다.


























