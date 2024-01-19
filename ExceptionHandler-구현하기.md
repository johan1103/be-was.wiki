# ExceptionHandler구현

스프링에서는 `DispatcherServlet`이후 발생하는 모든 Exception에 대해서 일괄적으로 Handling하는 방식을 선택하고 있다. 해당 방식이 `ExceptionResolver`에게 최대한 예외 핸들링에 대한 책임이 집중되어 있는 구조라고 생각했고 이를 참고해서 구현해보았다.

다음은 직접 구현한 `ExceptionHandler`의 구조이다.
(Exception관련 부분 외의 구현에 대한 설명은 [여기](https://github.com/johan1103/be-was/wiki/WAS-%EA%B5%AC%ED%98%84(Connector-%EC%9D%B4%ED%9B%84))에서 확인할 수 있다.)

<img src="https://github.com/johan1103/be-was/assets/71641610/7cbdc2d0-c9b1-4e39-b058-e78411041067" width="500"/>

RequestHandler에서 Exception을 catch하고 모든 exception에 대한 처리는 ExceptionResolver에게 위임하는 방식이다.

## `RequestHandler.class run()`

`controllerMapper`와 `parameterMapper`를 호출하고 `controllerHandler.handleController()`를 실행했던 부분을 try-catch문으로 감싸주고, exception이 catch되었다면 `exceptionResolver`가 동작하도록 바꾸었다. exceptionResolver는 `MyHttpServletResponse`를 반환한다.

**💻 RequestHandler.class run()**

기존 코드

```java
controllerMapper.findAppropriateControllerMethod(controllerHandler, httpServletRequest.getUri());
//ParameterMapper로부터 Method의 파라미터들을 MyHttpServletRequest가 가지고 있는 쿼리 파라미터에서 추출해 주입한다.
parameterMapper.findAppropriateParameter(controllerHandler, httpServletRequest);
httpResponse = controllerHandler.handleController();
```

바뀐 코드

```java
try {
  //ControllerMapper로부터 요청을 수행할 수 있는 Method를 가져온다.
  controllerMapper.findAppropriateControllerMethod(controllerHandler, httpServletRequest.getUri());
  //ParameterMapper로부터 Method의 파라미터들을 MyHttpServletRequest가 가지고 있는 쿼리 파라미터에서 추출해 주입한다.
  parameterMapper.findAppropriateParameter(controllerHandler, httpServletRequest);
  //Method를 실행할 수 있는 조건(실행할 Method, Method에 필요한 파라미터값, 실행할 Method를 가지고 있는 객체)이
  //다 갖춰졌기 때문에 해당 Method를 ControllerHandler가 실행한다.
  httpResponse = controllerHandler.handleController();
}catch (Exception e){
  httpResponse = exceptionResolver.resolve(e);
}
```

## `ExceptionResolver.class`

초기에 생성 시 RuntimeException을 상속받는 Class들을 key값으로 Method들을 HashMap형태로 저장한다.

Exception을 resolve할 때에는 `mappedMethod`에서 파라미터로 받은 exception을 key값으로 탐색한다.

**💻 ExceptionResolver.class**

```java
private final HashMap<Class<? extends RuntimeException>, Method> mappedMethod = new HashMap<>();

public ExceptionResolver(){
  Method[] methods = exceptionHandler.getClass().getDeclaredMethods();
  for (Method m : methods){
    ExceptionHandler annotation = m.getAnnotation(ExceptionHandler.class);
    if(annotation!=null){
      mappedMethod.put(annotation.value(),m);
    }
  }
}

public MyHttpServletResponse resolve(Exception e){
  MyHttpServletResponse response = null;
  Method handleMethod = mappedMethod.get(e.getClass());
  try {
    if(handleMethod!=null)
      response=(MyHttpServletResponse) handleMethod.invoke(exceptionHandler,e);
  }catch (Exception resolverException){
    logger.error(resolverException.getMessage());
  }
  if(response==null)
    response=new MyHttpServletResponse();
  return response;
}
```

## `GlobalExceptionHandler.class`

handling을 원하는 Exception클래스를 `@ExceptionHandler`에 매핑한다.

`ExceptionResolver`가 해당 Method들을 HashMap의 value로 가지고 있다.

**앞으로 개발하면서 Handling하고 싶은 Exception이 있다면 해당 클래스에 함수 하나만 작성하면 된다.**

**💻 GlobalExceptionHandler.class**

```java
public class GlobalExceptionHandler {
  @ExceptionHandler(InvalidParameterException.class)
  public MyHttpServletResponse invalidParameterHandler(InvalidParameterException e){
    return null;
  }
}
```

**💻 ExceptionHandler.class**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface ExceptionHandler {
  Class<? extends RuntimeException> value() default RuntimeException.class;
}
```

## 정리

 ExceptionHandler를 구현하면서 얻은 유연성은 다음과 같다.

1. 특정 Exception에 대한 Http응답을 커스텀하고 싶다면 GlobalExceptionHandler에 @ExceptionHandler와 특정 Exception의 클래스를 가지고 메서드 하나만 작성해주면 된다.
    
    **다른 객체의 수정이 없어도 ExceptionHandling을 유연하게 추가할 수 있다.**
    
2. **모든 Http처리과정을 담당하는 RequestHandler가 Exception을 받기 때문에 어떤 객체에서 발생한 Exception이던 일괄적으로 GlobalExceptionHandler에서 처리가 가능하다.**