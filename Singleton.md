# 싱글톤과 정적 클래스
 
## 싱글톤의 개념
* 클래스의 인스턴스를 하나만 생성하고 생성된 인스턴스를 어디서든 참조할 수 있도록 하는 패하는 패턴

## 사용 이유
* 하나의 인스턴스만 사용하기 때문에 메모리 낭비를 방지 -> 고정된 메모리 영역을 가짐 
* 생성되는 인스턴스는 전역이기 때문에 다른 클래스의 인스턴스들이 데이터를 공유하기 쉬움? -> 무슨 말이지..
* 공통된 객체를 여러개 생성해야 하는 상황에 많이 사용 (ex. DBCP(DataBase Connection Pool))

## 싱글톤과 정적 클래스 차이
| | 싱글톤 | 정적클래스 |
|:---: | :---: | :---: |
| 인터페이스 구현 | 가능 | 불가능 |
| override | 가능 | 불가능 |
| load | lazy loading 가능 | static binding으로 빠르게 로딩 |

## 싱글톤 구현
* 현재 클래스가 로드될 때 인스턴스가 바로 생성되게 만들었는데 이는 사용하지 않더라도 인스턴스가 항상 생성되기에 단점이 될 수 있다. 
* 그럼 필요한 시점에 인스턴스를 생성하면 되지 않을까? (확인하는 시점에 null인 경우 초기화하여 사용하는 방식) - `Lazy Initialization`
  * 멀티 스레드 환경에서는 스레드 세이프하지 않음
  * 왜? -> 인스턴스를 생성하지 않은 상태에서 동시에 여러 스레드에서 동시에 호출을 하면 모두 null이라고 판단하여 여러개의 인스턴스 생성됨 
* `Bill Pugh Solution` 을 사용하면 스레드 세이프하게 생성할 수 있음 
  * 클래스가 로드될 때 인스턴스가 생성되므로 멀티 스레드 환경에서도 안전하게 사용가능  
  * static inner class 사용
  <img src="https://user-images.githubusercontent.com/115435482/230320146-e9b7bc4c-a313-4729-858f-99edfa7bd064.png">


> 나의 고민
> * 싱글톤 패턴은 언제 사용하는 것이 더 유용할까?
> (대부분의 블로그 글에서는 정적 클래스는 객체지향적인 관점에서 지양하는 것이 좋다고 함...)
> 정적 클래스를 사용하는 대표적인 예시 : `java.lang.Math`
> 싱글톤 패턴을 사용하는 대표적인 예시 : `java.lang.Runtime`


### 참고자료
[10분 테코톡](https://www.youtube.com/watch?v=C6CczyrkYXU)
[singleton patter vs static class](https://javarevisited.blogspot.com/2013/03/difference-between-singleton-pattern-vs-static-class-java.html#axzz7y5ESbfSi)
[싱글톤 구현 방법](https://dzone.com/articles/all-about-the-singleton)!