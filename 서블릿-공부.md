# Web.xml 분석

DD(Deployment Descriptor : 배포 설명자) 라고 불리기도 하며, Web Application의 설정파일이다.

## Listener

### 용도
 어떠한 이벤트가 발생하면 호출되어 처리하는 객체이다.

### 사용하기
 * 인터페이스를 제공받아 구현해야한다.
 **ServletContextListener** : 웹 에플리케이션 시작과 종료시 자동으로  
                              발생되는 이벤트를 수행하기 위한 메소드를 정의한 인터페이스 이 인터페이스를 사용해보자
**XML 작성**
```xml
    <listener>
        <listener-class>TestServletContextListener</listener-class>
    </listener>
```
**JAVA 작성**
```java
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

public class TestServletContextListener implements ServletContextListener {

    public void contextInitialized(ServletContextEvent servletContextEvent) {
        System.out.println("=============컨텍스트 시작시 로그 출력 START ==================");
    }

    public void contextDestroyed(ServletContextEvent servletContextEvent) {
        System.out.println("=============컨텍스트 종료시 로그 출력 END ==================");
    }
}
```

톰캣 애플리케이션 시작시 다음과 같이 실행 됨을 알 수 있다.
  
![image](https://user-images.githubusercontent.com/81105748/182019468-d9b89d4b-8516-47f7-8457-38f8f131ee4c.png)


***

## servlet & servlet-mapping 

### 용도
 서블릿 실행에 관한 정보를 설정 할 수 있다.    
 **servlet-name** : 서블릿 클래스를 단축된 이름으로 있게 도와준다.  
 **servlet-class** : 서블릿에 등록할 클래스이다.  
 **init-param** : 서블릿에 변수를 전달할 때 사용한다.
 * **param-name** : 서블릿측에서 여기에 지정한 대소문자,철자를 구분하여 정확히 일치하는 변수의 이름을 찾아 값을 추출한다.  
 * **param-value** : param-name에 저장되는 변수의 값을 지정한다.  

 **load-on-startup** : 서블릿 객체가 생성되는 우선순위를 정한다.   

 **Servlet Mapping** : URL패턴을 지정하여 해당 URL 접근시 해당 서블릿에 접근 할 수 있게 해준다.  
 **servlet-name** : 위에서 지정한 서블릿 이름이다.  
 **url-pattern** : servlet에 접근하기 위한 url 패턴이다. 과거에는 *.do와 같이 요청을 경로를  
               끝에서 제한 하고 있었는데, 현재에는 filter , interceptor를 통해 인증 , 권한을 체크하기 때문에  
               / 로 하여 모든 경로를 받아 줄 수 있게 처리하고 있다.


### 사용하기
   마찬가지로 servlet인터페이스를 구현하여 사용 할 수 있다.  
**XML 작성**
```xml
   <servlet>
        <servlet-name>test-servlet</servlet-name>
        <servlet-class>TestServlet</servlet-class>
        <init-param>
            <param-name>testParam</param-name>
            <param-value>helloServlet</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>test-servlet</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
```
**JAVA 작성**
```java
import javax.servlet.*;
import java.io.IOException;

public class TestServlet implements Servlet {

    public void init(ServletConfig servletConfig) throws ServletException {
        System.out.println("============Sevlet Init  ============> initParameter =  " + servletConfig.getInitParameter("testParam"));
    }

    public ServletConfig getServletConfig() {
        return null;
    }

    public void service(ServletRequest servletRequest, ServletResponse servletResponse) throws ServletException, IOException {

    }

    public String getServletInfo() {
        return null;
    }

    public void destroy() {
        System.out.println("============Sevlet destory  ============");
    }
}
```  
마찬가지로 위 xml에서 등록한 init 파라미터를 확인할 수 있다.
![image](https://user-images.githubusercontent.com/81105748/182027278-b0aebd56-dd0a-4d15-b8f4-6e0b7fcead61.png)

***
    
## filter & filter-mapping

### 용도
 서블릿과 같이 요청에 따라 작동하는 클래스 이지만, 다른 필터나 서블릿에서 요청처리가 계속 되도록  
 허용/불가 처리 할 수 있다. xml구조는 servlet과 흡사해서 생략 하겠다.  

### 사용하기  
**XML 작성**
```xml
    <filter>
        <filter-name>test-filter</filter-name>
        <filter-class>TestFilter</filter-class>
        <init-param>
            <param-name>filterParam</param-name>
            <param-value>Test Filter Param</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>test-filter</filter-name>
        <servlet-name>test-servlet</servlet-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
```
**JAVA 작성**
```java
import javax.servlet.*;
import java.io.IOException;

public class TestFilter implements Filter {

    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("===============Filter Start =========== init param : " + filterConfig.getInitParameter("filterParam") );
    }

    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        System.out.println("========Filter ================ request ServerPort :  " +servletRequest.getServerPort());
        filterChain.doFilter(servletRequest,servletResponse);
    }

    public void destroy() {
        System.out.println("==============Filter Destroy =================" );
    }
}
```

![image](https://user-images.githubusercontent.com/81105748/182027956-557aa866-82d2-4c0e-ac05-0af31279f3d2.png)  

**Servlet Listener - > Filter  -> Servlet순으로 실행되는 것을 확인 할 수 있다.**

***

## error-page

### 용도  
클라이언트에게 error코드마다의 페이지를 보여주기 위해 매핑하는 태그
 **error-code** : 매핑될 에러코드 번호를 등록해준다.  
 **location** : 보여줄 에러페이지를 등록해준다.  

### 사용하기  
**XML작성**  
```xml
    <error-page>
        <error-code>404</error-code>
        <location>/WEB-INF/views/error/error.jsp</location>
    </error-page>
```
**HTML 작성**
```html
<html>
<head>
    <title>에러페이지</title>
</head>
<body>
    <h1>404 에러시 보여주는 페이지</h1>
</body>
</html>
```

참고 URL : https://tlatmsrud.tistory.com/35
           https://nosleep.tistory.com/13