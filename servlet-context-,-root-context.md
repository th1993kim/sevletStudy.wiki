### **Spring이 사용하는 Dispatcher Servlet속의 servlet-context와 root-context 파헤치기 **

![DispatcherServlet 구조](https://user-images.githubusercontent.com/81105748/182028960-2fba5afe-8325-417d-9cd1-7bbbf118f231.png)

## servlet-context

### 용도
  Servlet에 대한 **Context**를 설정한다. 대중적으로 사용하고 있는 등록되는 Bean이나 
설정을 설명해보자면 다음과 같다.  
 * **HandlerMapping** : 등록되어있는 URL들을 loop돌면서 적절한 Handler를 찾아준다.  
 * **Controllers** : 위에서 찾은 Handler로 Model처리와 View전달 수행한다.
 * **ViewResolver** : 클라이언트에게 제공할 View 템플릿 (주로 Jsp)을 매핑시켜주는 클래스이다. prefix와 suffix 속성을 사용하여   
  Controller에서 view반환시 경로만 써주어 해당 view를 매핑시켜줄 수 있다.   
 
**현재에는 spring이 제공하는 어노테이션 기반으로 설정을 처리하기 때문에 해당 내용들이 많이 빠져있는 상태이다.**

***


## root-context

### 용도
 위에서 찾은 Handler 이후 작동하는 Service 레이어와 Repository 레이어에 대한 설정을 작성하는 xml이다.  
주로 비즈니스 로직과 관련된 설정을 해준다. 예시를 들면 다음과 같다.   
* **Service** : Controller에서 전달받은 모델을 비즈니스 로직처리 해주는 클래스이다.  
* **Repository** : Service에서 전달받거나 혹은 요청받은 DB접근, 처리를 하는데 사용하는 클래스이다. 
* 그 외 DB정보, Datasource(DB) , DB트랜잭션 처리, DB Connection Pool, MyBatis 설정  
  
**마찬가지로 spring이 제공하는 어노테이션 기반으로 설정을 처리하기 때문에 Bean등록에 대한 부분이 많이 빠져있다..**
 




