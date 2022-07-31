## **여기서 부터는 직접 작성하지 않고, 어떠한 것들이 등록되어 사용되는지 설명하겠습니다.

![DispatcherServlet 구조](https://user-images.githubusercontent.com/81105748/182028960-2fba5afe-8325-417d-9cd1-7bbbf118f231.png)

## servlet-context

### 용도
  Servlet에 대한 **Context**를 설정한다. 대중적으로 사용하고 있는 등록되는 Bean이나 
설정을 설명해보자면 다음과 같다.  
 * **HandlerMapping** : 등록되어있는 URL들을 loop돌면서 적절한 Handler를 찾아준다.  
 * **Controllers** : 위에서 찾은 Handler로 로직 기능을 수행한다.
 * **ViewResolver** : 클라이언트에게 제공할 View 템플릿 (주로 Jsp)을 매핑시켜주는 클래스이다. prefix와 suffix 속성을 사용하여   
  Controller에서 view반환시 경로만 써주어 해당 view를 매핑시켜줄 수 있다.   
 
**현재에는 spring이 제공하는 어노테이션 기반으로 설정을 처리하기 때문에 해당 내용들이 많이 빠져있는 상태이다.**