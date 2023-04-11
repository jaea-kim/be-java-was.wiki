# HTTP Status Code 
## 상태 코드
> 클라이언트가 보낸 요청의 처리 상태를 응답에서 알려주는 기능 
### 2xx (successful) : 요청 정상 처리
1. **200 OK**   
요청 성공   
2. **201 Created**    
요청 성공하여 새로운 리소스가 생성된 경우 (POST 요청 시 주로 사용)   
생성된 리소스는 응답의 `Location` 헤더 필드로 식별   
*post 요청 시 서버에서 리소스 생성 후 그 리소스에 대한 URI도 서버에서 생성*

### 3xx (redirection) : 요청을 완료하려면 유저 에이전트(클라이언트 프로그램, 웹브라우저)의 추가 조치 필요
> **redirection**   
> 웹 브라우저는 3xx 응답의 결과에 Location 헤더가 있으면 Location 위치로 자동 이동
#### 영구 redirection
리소스의 URI가 영구적으로 이동했을 때 사용
1. **301 Moved Permanently**   
redirect 시 요청 메서드가 `GET`으로 변하고 body가 제거될 수 있음(주로 사용)
2. **308 Permanent Redirect**   
301과 기능은 같지만 redirect 시 요청 메서드와 본문 유지   
*URL이 변경되면 내부도 변경되는 경우가 많아 거의 사용하지 않음)*

#### 일시적인 redirection
1. **302 Found**   
redirect 시 요청 메서드가 `GET`으로 변하고 본문이 제거될 수 있음 (주로 사용)
2. **307 Temporary Redirect**   
302와 기능은 같지만 요청 메서드와 본문 유지
3. **303 See Other**   
302와 기능은 같지만 요청 메서드가 `GET`으로 변경 (무조건)

> PRG (Post:Redirect:Get)   
> *일시적인 redirection 예시* 
> * post 요청 후 get 메서드로 redirect   
> * WHY -> post로 주문 후 새로고침 하면 중복 주문이 들어가게 되므로 주문 후에 주문 결과 화면은 get 메서드로 redirect하여 방지 

#### 기타 redirection
1. **304 Not Modified**   
로컬PC에 저장된 캐시를 재사용 -> 캐시로 redirect   
클라이언트에게 리소스가 수정되지 않았음을 알려주며 request에 body를 포함하면 안됨   
*조건부 GET, HEAD 요청 시 사용*

### 4xx (client error) : 클라이언트 오류, 잘못된 문법 등으로 서버가 요청을 수행할 수 없음
오류의 원인이 클라이언트에 있으므로 똑같은 재시도는 계속 실패함
1. **400 Bad Request**   
클라이언트가 잘못된 요청을 해서 서버가 요청을 처리할 수 없음
2. **401 Unauthorized**   
클라이언트가 해당 리소스에 대한 인증(로그인)이 필요   
3. request에 WWW-Authenticate 헤더와 함께 인증 방법을 설명
3. **403 Forbidden**   
서버가 요청을 이해했지만 승인을 거부함
인증 자격 증명은 있지만 (로그인이 됐지만) 접근 권한이 불충분한 경우 (ex. 관리자만 접속할 수 있는 페이지)
4. **404 Not Found**   
요청 리소스가 서버에 없음   
클라이언트가 권한이 부족한 리소스에 접근하여 해당 리소스를 숨기고 싶을 때도 사용 

### 5xx (server error) : 서버 오류, 서버가 정상 요청을 처리하지 못함
1. **500 Internal Server Error**   
서버 내부 문제로 오류 발생(애매하면 대부분)
2. **503 Service Unavailable**
서버가 일시적인 과부하 또는 예정된 작업으로 잠시 요청을 처리할 습 없음
