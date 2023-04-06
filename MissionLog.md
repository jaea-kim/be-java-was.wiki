# 웹서버1
## 1단계 : index.html 응답
### Http Request Header 출력하기
<img src="https://user-images.githubusercontent.com/115435482/229429823-dde4fe7a-5191-4a1e-8d10-6b36549f0ada.png">

### 가입하기 눌렀을 때 나오는 url 
<img src="https://user-images.githubusercontent.com/115435482/229461028-9f540810-59df-4d09-89a2-46e5ceac2f64.png">

> * 싱글톤 사용할 때 주의할 점   
> **상태를 가진 객체로 만들면 안된다.**
> 앱 내의 단  한개의 인스턴스가 존재하고, 이를 전역에서 접근할 수 있다면 각기 다른 스레드에서 객체의 상태를 마구잡이로 변경시킬 여지가 있다. 