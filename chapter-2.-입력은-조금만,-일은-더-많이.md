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
class Person(val name: String, var age: int)

val p = new Person("Dean Wampler", 29)
p.name
p.age

p.name = "Buck Trends" // Error!!!!
p.age = 30
```