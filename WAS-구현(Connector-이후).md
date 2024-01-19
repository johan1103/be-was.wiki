# WAS 구현(Connector 이후)

특정 커넥터로 Http요청 관련 정보들을 읽어왔다면 이후에는 해당 요청을 처리할 수 있는 서비스 로직을 작성해주어야 한다.

### 학습 목표

학습 목표와 요구 사항을 보면서 단순히 요구 사항이 동작되게 하는 코드보다는, 서비스 로직을 작성할 때 추가적인 코드 수정이 최소화 되는 확장성 있는 서버를 공부해보며 해야겠다고 생각했다.

자주 사용되는 was 중에 하나는 톰캣이 있다. SpringBoot와 MVC 프레임워크를 사용하는 경우에는 내장 톰켓과 함께 스프링의 MVC의 DispatcherServlet이 톰캣 내부 서블릿 컨텍스트에 등록이 된다. 

이러한 개발환경에서 새로운 EndPoint를 처리하는 컨트롤러를 만들어주고 싶다면 **MVC 프레임워크 내부 코드를 고치치 않고도** @Controller와 @RequestMapping을 가지고 쉽게 컨트롤러를 만들 수 있다.

<aside>
💡 SpringBoot가 구현한 **DispatcherServlet부터 Controller에 닿기 전까지의 코드들을 수정하지 않고도** 우리는 자유롭게 컨트롤러를 추가하고, 파라미터도 자유롭게 받을 수 있다.

</aside>

이러한 Spring의 MVC구조가 **서비스 로직**과 **HTTP전&후 처리 로직**을 명확히 분리할 수 있는 장점이 있기 때문에 확장성이 좋은 코드라고 생각했다. 그래서 Spring의 MVC 프레임워크 구조를 많이 참고하면서 개발을 했다.

## Spring MVC

내장 톰캣과 Spring의 MVC 패턴을 사용해서 서버를 작성할 때, 우리는 간편하게 `@Controller`를 가진 컨트롤러 객체와 URI를 매핑하는 `@RequestMapping`만 사용하면 SpringBoot가 알아서 Http 요청이 들어왔을 때 해당 메서드를 호출해준다.

쿼리파라미터의 이름만 제대로 설정하면 원하는 파라미터를 컨트롤러의 메서드가 메서드 파라미터로 받아낼 수 있고 반환 값에 따라서 `html`파일을 응답할 수도, 객체를 직렬화한 `Json`형식의 데이터도 응답할 수 있다.

이러한 SpringBoot의 MVC 패턴 구현 방식은 **서비스 로직**과 **전처리 로직**을 명확히 분리할 수 있는 장점이 있고 학습 목표 중 하나인 “유지보수가 쉬운 코드”로 한 발짝 다가갈 수 있는 방향이라고 생각했다.

## 간단하게 알아보는 SpringBoot MVC 구조

<img src="https://github.com/johan1103/be-was/assets/71641610/43d3ad21-8408-41d5-a45e-77ced87609ed" width="500">

![mvcarch](https://github.com/johan1103/be-was/assets/71641610/43d3ad21-8408-41d5-a45e-77ced87609ed)


정말 추상적으로 각 객체의 핵심 역할들을 찾아보면 다음과 같다.

1. 핸들러(특정 URL에 맞는 컨트롤러 == 메서드) 찾기
2. controller 메서드에 들어가는 여러 파라미터 찾아내기.
3. 컨트롤러 호출해서 정적파일 리소스 위치 응답 받기
4. 정적파일 리소스 찾아서 Byte형태로 변환 후 응답하기

## Custom한 웹서버 구성

<img src="https://github.com/johan1103/be-was/assets/71641610/1caae2fd-1d0b-478f-a19f-828a1029a0bd" width="500">


다음은 직접 구현해본 웹 서버의 흐름이다.

각 클래스는 다음과 같은 역할을 가진다.

- **`RequestHandler`**
    
    Http Connection이 수립된 이후, Http 요청을 파싱하고 모든 요청 처리 흐름을 주도하는 클래스이다.
    
- **`ControllerMapper`**
    
    Http 요청을 수행할 수 있는 Method를 찾아낸다.
    
- **`ParameterMapper`**
    
    요청을 수행할 Method에 들어가는 파라미터를 Http 쿼리 파라미터에서 추출한다.
    
- **`Parser`**
    
    RequestHandler가 파싱한 Http 쿼리 파라미터는 전부 String value로 HashMap에 저장되어 있다.
    
    Method가 원하는 파라미터로 바꿔주는 인터페이스. (현재 구현체로 `IntegerParser`,`DoubleParser`,`StringParser`가 있다.)
    
- **`ControllerHandler`**
    
    `ControllerMapper` & `ParameterMapper`로부터 Method를 실행할 수 있는 조건들이 충족시켜지면, 서비스로직을 담당하는 Method를 호출한다.
    
    Controller로부터 String을 반환받아서 redirect 여부 판단을 하고 적절한 Http응답 헤더를 `MyHttpServletResponse`에 담아서 반환한다.
    
    `RequestHandler`에게 해당 요청까지 담당하게 할 수 있지만 그렇게 하면 필드값이 너무 많아지고 Method를 invoke하는 과정이 전부 `RequestHandler`의 메인로직에 들어가기 때문에 코드의 가독성이 떨어진다고 생각했다.
    
- **`HttpResponseBuilder`**
    
    `ControllerHandler`로부터 받은 `MyHttpServletResponse` 값을 토대로 Socket에 Http응답 정보를 작성한다.
    

## **`RequestHandler`**

TCP 요청이 수립되면 private method `printReceivedRequest`로 Http 요청 정보를 파싱해온다.

요청 정보는 `MyHttpRequestServlet` 객체에 담기고, Reflection API를 사용해서 주입시켜주었다.

MyHttpServletRequest가 파싱이 완료되면 다음과 같은 과정을 거친다.

**💻 RequestHandler.class**

```java
public void run() {
try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
  // TODO 사용자 요청에 대한 처리는 이 곳에 구현하면 된다.
	//try
	//.... http정보 파싱로직
	
	// 1번
  controllerMapper.findAppropriateControllerMethod(controllerHandler,httpServletRequest.getUri());
	// 2번
  parameterMapper.findAppropriateParameter(controllerHandler,httpServletRequest);
	// 3번
  MyHttpServletResponse httpResponse = controllerHandler.handleController();

  this.responseBuilder= new HttpResponseBuilder(new DataOutputStream(out));
	// 5번
  responseBuilder.flushHttpResponse(httpResponse);
	
	//..catch
}
```

1. `ControllerMapper`로부터 요청을 수행할 수 있는 Method를 가져온다.
2. `ParameterMapper`로부터 Method의 파라미터들을 MyHttpServletRequest가 가지고 있는 쿼리 파라미터에서 추출해 주입한다.
3. Method를 실행할 수 있는 조건이 다 갖춰졌기 때문에(실행할 Method, Method에 필요한 파라미터값, 실행할 Method를 가지고 있는 객체) 해당 Method 를 `ControllerMapper` ****와 `ParameterMapper` ****를 거쳐 수집한 `ControllerHandler` ****가 실행(invoke)한다.
4. 수행한 Controller의 ****Method를 통해 서비스로직을 수행하고 Http 응답정보를 받는다.
5. `responseBuilder`에게 socket에 http응답정보를 작성하도록 요청한다.

## **`ControllerMapper`**

Http 요청을 처리할 수 있는 컨트롤러 메서드들은 MyController라는 클래스 내부에서 Controller라는 어노테이션을 가지고 해당 어노테이션에 uri value값을 함께 가지고 있다.

Reflection API를 사용해서 MyHttpServletRequest가 가지고 있는 URI와 일치하는 value값을 @Controller내부에 가진 Method를 찾아낸다.

Method를 찾아낸 이후, Method를 실행할 myController인스턴스와 함께 해당 Method인스턴스를 `**ControllerHandler`** 의 필드값에 주입한다.

**💻 ControllerMapper.class**

```java
public void findAppropriateControllerMethod(ControllerHandler handler, String uri){
  MyController myController = new MyController();
	//MyController가 가진 모든 method 획득
  Method[] methods = myController.getClass().getDeclaredMethods();
  for (Method m : methods){
    Controller annotation = m.getAnnotation(Controller.class);
		//메서드가 @Controller를 가지고 있고 http요청 uri가 @Controller내부의 uri value와 일치하는지 검사
    if(annotation!=null && annotation.uri().equals(uri)){
			//일치하면 해당 method를 controller method로 선택.
      handler.setByControllerMapper(myController,m);
      return;
    }
  }
  throw new ControllerMapperException();
}
```

## **`ParameterMapper`**

**`ControllerHandler`** 에 들어있는 method로부터 파라미터정보들을 추출한다.

모든 parameter을 Parser list들과 MyHttpServletRequest 내부의 쿼리파라미터 값들을 통해 매핑한다.

method의 파라미터들을 전부 쿼리파라미터로부터 추출해냈다면 **`ControllerHandler`** 의 args값(method실행 시 파라미터들로 사용할 Object 배열)에 파라미터들을 주입한다.

**💻 ParameterMapper.class**

```java
public void findAppropriateParameter(ControllerHandler handler, MyHttpServletRequest request){
  //ControllerMapper가 찾아낸 method의 parameter 리스트 획득
  Parameter[] parameters = handler.getMethod().getParameters();
  //매핑된 parameter는 mappedParameters에 저장 (매핑 실패해도 null로 저장)
  List<Object> mappedParameters = new ArrayList<>();

  for(Parameter p : parameters){
    if(!p.isNamePresent())
      throw new ParameterMapperException();
    //파라미터의 이름, 변수타입 이름(Integer,Double..) 획득
    String parameterTypeName=p.getType().getSimpleName();
    String parameterName=p.getName();
    //쿼리파라미터에서 파라미터 이름에 맞는 value 획득
    String parameterValue = request.getQueryParameterValue(parameterName);

    boolean successParsing=false;
    for (Parser parser : parsers){
      //특정 Parser가 parsing이 가능할 때, 파싱 로직 수행
      if (parser.canParse(parameterTypeName)){
        Object convertedParameter = null;
        //parse수행, exception 발생시에는 mappedParameters에 null 삽입
        try {
          convertedParameter = parser.parse(parameterValue);
        }finally {
          mappedParameters.add(convertedParameter);
        }
        successParsing=true;
        break;
      }
    }
    if(!successParsing)
      throw new ParameterMapperException();
  }
  handler.setByParameterMapper(mappedParameters.toArray());
}
```

## **`ControllerHandler`**

Method를 실행할 수 있는 인스턴스, 서비스 로직을 수행할 수 있는 Controller클래스의 Method, 파라미터로 쓰일 Object배열 agrs가 준비되면 handleController method를 통해 컨트롤러 method를 실행(invoke)한다.

Controller로부터 String을 반환받아서 해당 값을 `MyHttpServletResponse`객체에게 생성자로 넘기면 적절한 Http응답 헤더를 담아서 반환한다.

**💻 ControllerHandler.class**

```java
public MyHttpServletResponse handleController() throws InvocationTargetException, IllegalAccessException {
  String controllerReturnValue="";
	//controller method를 실행하고 string값을 받음 (redirect uri 혹은 resource path)
  controllerReturnValue = (String) method.invoke(controllerInstance, args);
  return new MyHttpServletResponse(controllerReturnValue);
}
```

**💻 MyHttpServletResponse.class**

```java
//Controller로부터 적절한 응답을 받았을 때 호출하는 생성자
//redirect 여부를 우선적으로 구분 후 redirect여부에 따라 헤더값 & body값 다르게 설정
//예외가 발생했을 때 Http 예외 응답 정보를 담을 수 있도록 추가 생성자 작성 예정
public MyHttpServletResponse(String controllerReturnValue){
  headers.put("Content-Type","text/html;charset=UTF-8");
  int redirectIndex=controllerReturnValue.indexOf("redirect:");
	//redirect 응답일땐 redirectIndex는 0
  if(redirectIndex!=-1){
    this.httpStatus=HttpStatus.REDIRECT;
    headers.put("Location",controllerReturnValue.replace("redirect:",""));
    return;
  }
	//redirect 응답이 아닐 땐 200 응답
  this.httpStatus=HttpStatus.OK;
  setBody(controllerReturnValue);
}
```

## 정리

지금까지 구현된 기능을 통해 얻은 유연성은 다음과 같다.

1. **MyController 내부에서 @Controller 어노테이션을 통해 특정 uri로의 요청을 수행해 줄 method를 자유롭게 추가할 수 있다.**
    
    `**RequestHandler` & `ControllerMapper` & `ParameterMapper` 등등 다른 객체의 코드 수정 없이**
    
2. 어떤 Http 요청의 헤더값이 오더라도 유연하게 **`MyHttpServletRequest`** 객체에 매핑이 가능하다.
    
    

## 기타 코드

Http정보 파싱 로직

**💻 RequestHandler.class**

```java
//Socket 연결마치고 RequestHandler가 실행되는 시작점
public void run() {
      try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
					//InputStream으로부터 Http정보가져와 파싱
          MyHttpServletRequest httpServletRequest = printReceivedRequest(in);
          logger.debug("http request : {}",httpServletRequest.toString());
          ...
      }...
  }
//http 정보 파싱 메서드
private MyHttpServletRequest printReceivedRequest(InputStream in) throws IOException{
  BufferedReader br = new BufferedReader(new InputStreamReader(in,"UTF-8"));
  String line = URLDecoder.decode(br.readLine(), StandardCharsets.UTF_8);
  logger.debug("request line : {}",line);
	//Http Method & Version & URI 파싱
  MyHttpServletRequest servletRequest = MyHttpServletRequest.init(line);
  if(servletRequest==null)
      return null;
	//Http Header 파싱
  while(true){
      line=br.readLine();
      if (line.equals(""))
          break;
      logger.debug("header : {}",line);
      servletRequest.setFieldByName(line);
  }
  return servletRequest;
}
```

**💻 MyHttpServletRequest.class**

```java
//http 정보 파싱 후 Reflection API 사용해서 특정 field에 주입
public void setFieldByName(String line){
	//Http 헤더 형식 = "{헤더 key 값}: {헤더 value 값}"
  String[] strs = line.split(": ");
  String name=strs[0];
  String value=strs[1];
	//MyHttpServletRequest에 헤더의 key이름과 같은 필드가 없을 때는 NoSuchFieldException 발생
	//key이름과 일치하는 필드가 있을 때에는 field.set을 통해 주입, 없을 때에는 null로 남겨두기.
  try {
    Field field = this.getClass().getDeclaredField(name);
    field.setAccessible(true);
    field.set(this,value);
    field.setAccessible(false);
  }catch (NoSuchFieldException | IllegalAccessException e){
    logger.error(e.getMessage());
  }
}
```