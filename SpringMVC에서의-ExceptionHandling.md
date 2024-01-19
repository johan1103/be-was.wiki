# SpringBoot ExceptionHandler

SpringBoot MVC에서는, 서비스 로직(Coontroller 이후)에서 따로 try-catch를 해주지 않아도, Exception을 throw한 다음 특정 메서드에서 핸들링을 할 수 있는 기능을 쓸 수 있다.
또한 원하는 Http에러 코드를 설정해 Exception을 핸들링하는 방법도 있다.

이런 기능들은 개발자가 try-catch문과 같은 부수적인 코드를 쓰는 부담을 덜어주기 때문에 서비스 로직에 코드 개발을 집중할 수 있고 가독성 또한 향상시키는 효과를 가져온다.

직접 구현한 BE-WAS에서도 controller이후 혹은 RequestHandler내부에서 exception이 발생했을 때 일괄적으로 하나의 객체가 exception을 handling하는 기능을 구현해보고자 한다.

이번 글에서는 스프링의 @RestControllerAdivce가 어떻게 DispatcherServlet이후에 발생하는 모든 Exception을 일괄적으로 처리할 수 있는지 알아보자.

## RestControllerAdvice

SpringBoot가 지원하는 Exception handling방법에는 여러가지가 있다.

1. ResponseStatus
2. ResponseStatusException
3. ExceptionHandler
4. ControllerAdvice, RestControllerAdvice

이 중에서 **ControllerAdivce, RestControllerAdivce**는 @RequestHandler 어노테이션을 사용해서 해당 어노테이션 내부 Exception value에 맞는 Exception이 throw되었을 때 해당 어노테이션이 달려있는 메서드를 호출해서 Exception을 핸들링 한다. 1~3번 방법보다 자유도와 확장성이 높기 때문에 해당 방법을 위주로 살펴보고 구현할 때 참고하고자 한다.

# Spring MVC 구조

Spring MVC는 그림과 같은 구조로 이루어져 있다.

<img src="https://github.com/johan1103/be-was/assets/71641610/8d739731-9cf9-4149-8681-cd74523648b9" width="500">


이 흐름 어딘가에서 try-catch가 동작해서 controller에서 throw한 Exception을 받아낼 것이다.

위의 포인트를 찾는다는 목적으로 디버깅을 진행해보자.

## 예제 코드

예제로 만든 컨트롤러이다. 쿼리파라미터로 1~5사이의 숫자를 주면 해당 번호에 맞는 Exception이 throw된다.

**이후에 디버깅할 모든 요청은 KthException5가 throw되도록 /exception?exceptionId=5 로 요청을 하겠다.**

<img width="685" alt="image" src="https://github.com/johan1103/be-was/assets/71641610/64aff731-6983-4731-b445-927c1562b895">


예시로 throw할 직접 만든 KthException5클래스다. RuntimeException을 상속받고 있다.

<img width="408" alt="image" src="https://github.com/johan1103/be-was/assets/71641610/c77afd58-d216-4f3d-a441-9652d10c7352">

@RestControllerAdivce와 @ExceptionHandler 어노테이션으로 KthException1.class와 KthException5.class를 핸들링할 수 있도록 설정해주었다.

만약 controller가 KthException1.class 혹은 KthException5.class를 throw했을 경우, 각각 handleKthException1(), handleKthException5()가 실행될 것이다.

<img width="788" alt="image" src="https://github.com/johan1103/be-was/assets/71641610/68d7c7cd-054b-4598-83c4-2cabe38822b9">

---

# 테스트 해보기

## DispatcherServlet

다음은 DispatcherServlet에서 가장 앞단에서 http 요청을 받아 수행하는 doDispatch 메서드의 코드이다.

코드 전체는 조금 복잡하기 때문에 이해하기 쉽도록 핵심 부분만 가져왔다.

(1) 핸들러 매핑을 getHandler 메서드를 통해 진행한다.

<img width="1056" alt="Untitled" src="https://github.com/johan1103/be-was/assets/71641610/66049f4b-4e61-44da-8d7b-5fa62c879784">


다음과 같이 mappedHandler 내부에는 요청한 uri에 맞는 HandlerMethod가 담겨있다.

<img width="1104" alt="Untitled 1" src="https://github.com/johan1103/be-was/assets/71641610/9437acf6-ccf5-4f7d-bf87-98d250948d12">


HandlerMethod 내부를 살펴보면 요청을 수행할 수 있는 컨트롤러의 메서드(Reflection API, Method)와 해당 메서드를 가지고 있는 객체의 bean이 들어있다.

(2) 매핑된 handler를 토대로 HandlerAdapter를 획득한다.

<img width="484" alt="Untitled 2" src="https://github.com/johan1103/be-was/assets/71641610/746c091a-d93a-4dec-8c03-83b5594750b4">

`@RequestMapping`, `@GetMapping`과 같이 어노테이션 기반으로 URI 매핑을 한 컨트롤러가 찾아진다면 `RequestMappingHandlerAdapter`가 HandlerAdapter의 구현체로 들어온다.

(4) **ha.handle 메서드가 위의 그림에서 DispatcherServlet→핸들러 어댑터로 넘어가는 부분이다.**

해당 메서드의 흐름을 쭉 따라가면 핸들러(controller)의 메서드를 실행하는 코드를 만날 수 있다.

(5) **나중에 확인해 볼 수 있는데, 이 부분이 Controller 이후 서비스 로직에서 던진 Exception을 catch하는 부분이다.**

catch한 exception은 나중에 `ExceptionHandler`에게 전달되어서 handling하게 된다.

```java
protected void doDispatch(HttpServletRequest request, HttpServletResponse response) throws Exception {
		....
		try {
			ModelAndView mv = null;
			Exception dispatchException = null;
			try {
				....
				// Determine handler for the current request.
// 핸들러 매핑 ---- (1)
				mappedHandler = getHandler(processedRequest);
				if (mappedHandler == null) {
					noHandlerFound(processedRequest, response);
					return;
				}
				// Determine handler adapter for the current request.
// 핸들러 어댑터 획득 ---- (2)
				HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
				.....
// 인터셉터의 preHandle() 실행
				if (!mappedHandler.applyPreHandle(processedRequest, response)) {
					return;
				}
// *** 핸들러 어댑터 실행 *** --- (4)
				// Actually invoke the handler.
				mv = ha.handle(processedRequest, response, mappedHandler.getHandler());

				.....
// 인터셉터의 postHandle() 실행
				mappedHandler.applyPostHandle(processedRequest, response, mv);
			}
//**********Controller에서 Throw한 Exception이 받아지는 지점********** ---- (5)
			catch (Exception ex) {
				dispatchException = ex;
			}
			processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);
		}
		catch (Exception ex) {
			triggerAfterCompletion(processedRequest, response, mappedHandler, ex);
		}
		catch (Throwable err) {
			triggerAfterCompletion(processedRequest, response, mappedHandler,
					new ServletException("Handler processing failed: " + err, err));
		}
		finally {
			....
		}
	}
```

## RequestMappingHandlerAdapter

(1) `handlerMethod`를 통해 컨트롤러를 실행할 `ServletInvocableHandlerMethod`를 획득한다.

<img width="895" alt="Untitled 3" src="https://github.com/johan1103/be-was/assets/71641610/f4117fe6-70dd-4657-85ef-b1b5c76ff4ea">


`invokeHandlerMethod` 에는 실행하기 위한 method, parameter, bean이 들어있다.

(2) `ServletInvocableHandlerMethod`가`invokeAndHandle` 를 호출한다. (Controller Method를 invoke하는 메서드로 이어진다.)

```java
protected ModelAndView invokeHandlerMethod(HttpServletRequest request,
			HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {
		....
		ServletWebRequest webRequest = new ServletWebRequest(request, response);
//컨트롤러를 실행할 ServletInvocableHandlerMethod를 획득한다. ---- (2)
		ServletInvocableHandlerMethod invocableMethod = createInvocableHandlerMethod(handlerMethod);
		....

//ModelAndView를 담을 수 있는 mavContainer 생성 ---- (3)
		ModelAndViewContainer mavContainer = new ModelAndViewContainer();
		... //mavContainer 전처리

		...
//**** invocableMethod에게 method 실행하도록 요청 **** ---- (4)
		invocableMethod.invokeAndHandle(webRequest, mavContainer);

		...

		return getModelAndView(mavContainer, modelFactory, webRequest);
}
```

## ServletInvocableHandlerMethod

method를 직접 invoke하는 클래스다.

(1) method가 invoke되는 지점이다.

method는 컨트롤러의 메서드인것을 확인할 수 있다.

<img width="966" alt="Untitled 4" src="https://github.com/johan1103/be-was/assets/71641610/8f15a5f9-75db-467c-a228-9615ee3e9c52">


해당 부분의 코드를 확인해보면 invoke 메서드를 try-catch문으로 감싼 것을 확인할 수 있다. 만약 컨트롤러 이후의 서비스 로직에서 exception을 throw하게 되면 해당 exception은 `InvocationTargetException` 내부에 감싸져서 throw되게 된다.

<img width="731" alt="Untitled 5" src="https://github.com/johan1103/be-was/assets/71641610/c38650e3-7785-4791-824a-e7cc0a9a2852">

`InvocationTargeException` 내부를 확인해보면 Controller가 throw한 Exception이 들어있음을 확인할 수 있다. 내부에 들어있는 Exception을 얻기 위해서는 getCause()메서드를 호출해야한다.

<img width="740" alt="Untitled 6" src="https://github.com/johan1103/be-was/assets/71641610/557942eb-a944-4238-ad44-17cac83e415b">


**하지만 여기서의 try-catch문에서는 Exception을 handling하지 않는다.** 그저 Reflection API에게 받은 Exception을 받아서 Controller에서 발생한 Exception을 추출한 후 해당 Exception을 다시 throw하는 방식이다.

<aside>
💡 **디버거를 통해 다음 코드 흐름을 보면 해당 Exception이 바로 DispatcherServlet까지 전달되는 것을 확인할 수 있다.**

</aside>

<img width="1093" alt="Untitled 7" src="https://github.com/johan1103/be-was/assets/71641610/3fec71ac-62d3-43b6-836d-dc8e3790d739">


```java
public void invokeAndHandle(ServletWebRequest webRequest, ModelAndViewContainer mavContainer,
			Object... providedArgs) throws Exception {
	Object returnValue = invokeForRequest(webRequest, mavContainer, providedArgs);
	....
	mavContainer.setRequestHandled(false);
	....
}

public Object invokeForRequest(NativeWebRequest request, @Nullable ModelAndViewContainer mavContainer,
		Object... providedArgs) throws Exception {
	Object[] args = getMethodArgumentValues(request, mavContainer, providedArgs);
	...
	return doInvoke(args);
}

// 메서드 실행하는 부분
protected Object doInvoke(Object... args) throws Exception {
	Method method = getBridgedMethod();
	try {
		....
//****Reflection API로 메서드 실행**** ---- (1)
		return method.invoke(getBean(), args);
	}
	catch (IllegalArgumentException ex) {
			.....
	}
	catch (InvocationTargetException ex) {
		// Unwrap for HandlerExceptionResolvers ...
		Throwable targetException = ex.getCause();
		if (targetException instanceof RuntimeException runtimeException) {
			throw runtimeException;
		}
		else if (targetException instanceof Error error) {
			throw error;
		}
		else if (targetException instanceof Exception exception) {
			throw exception;
		}
		else {
			throw new IllegalStateException(formatInvokeError("Invocation failure", args), targetException);
		}
	}
}

```

## 다시 DispatcherServlet

Exception이 catch되었든 안되었든, DispatcherServlet은 processDispatcherResult를 호출한다.

이때 **파라미터로 exception을 받고 만약 exception이 null이 아니라면(ha.handle이후에 exception이 throw되었다면) exception을 resolve하기 위해 작업을 시작한다.**

<img width="723" alt="Untitled 8" src="https://github.com/johan1103/be-was/assets/71641610/916c807d-35c0-4de1-95bb-fc851c46c098">

resolveException메서드에서 Exception을 적절히 핸들링할 수 있는 resolver들을 모두 시도해본다.

resolver는 총 세개가 있다.

- ExceptionHandlerExceptionResolver
- ResponseStatusExceptionResolver
- DefaultHandlerExceptionResolver

`@RestControllerAdvice`& `@ExceptionHandler` 로 resolve하는 방식은 `ExceptionHandlerExceptionResolver` 가 수행한다.

(해당 resolver들에 대해서 더 자세히 알고자 한다면 [https://mangkyu.tistory.com/205](https://mangkyu.tistory.com/205) 이 블로그 글을 추천한다.)

<img width="793" alt="Untitled 9" src="https://github.com/johan1103/be-was/assets/71641610/a6207797-37fa-4e5d-9b0d-b8021503fe59">

<img width="730" alt="Untitled 10" src="https://github.com/johan1103/be-was/assets/71641610/3f971c22-5cde-413c-8ba7-e536605dea62">


`ExceptionHandlerExceptionResolver`는 최종적으로 `resolveMethodByException` 메서드를 호출하면서 Exception을 Handling할 method를 찾는다.

<img width="880" alt="Untitled 11" src="https://github.com/johan1103/be-was/assets/71641610/deb1cf7d-a59d-41f2-9ef7-f30f6dd1a6cc">

<img width="840" alt="Untitled 12" src="https://github.com/johan1103/be-was/assets/71641610/56cada2b-9460-4241-b1df-104d1788f01c">

<img width="527" alt="Untitled 13" src="https://github.com/johan1103/be-was/assets/71641610/6faff2fe-fafb-4a3c-80e1-70bdc2944eb6">


`lookupCache` 메서드를 통해 이전에 resolve한 전적이 있다면 Method를 바로 가져온다.

만약 없다면 `getMappedMethod`를 통해 직접 찾고, 찾은 이후에 `exceptionLookupCache`에 등록한다.

<img width="656" alt="Untitled 14" src="https://github.com/johan1103/be-was/assets/71641610/6cc2c0e9-e606-405e-8349-5aedc1b19474">


**Exception을 handling할 수 있는 Method를 찾아내는 핵심 로직이다.** this.mappedMethods에는 `@RestControllerAdvice` 내부에 `Exception`이 매핑되어 있는 메서드들이 `HashMap<Class,Method>` 자료구조로 존재한다. (key : Exception클래스, Method : handling하는 method)

`isAssignableFrom`은 `Class` 클래스가 특정 클래스 객체를 상속받고 있는지 확인하는 메서드이다. 여러개가 등록될 수 있으므로 sort이후 가장 우선순위가 높은 method를 return한다.

<img width="633" alt="Untitled 15" src="https://github.com/johan1103/be-was/assets/71641610/009ddd16-ff53-4d3c-ba4d-f73edf6af161">

<img width="1095" alt="Untitled 16" src="https://github.com/johan1103/be-was/assets/71641610/90776922-dbfb-4451-be1d-132def92e21d">

<img width="811" alt="Untitled 17" src="https://github.com/johan1103/be-was/assets/71641610/9c9af857-42e3-4980-bc1e-6331a71b0742">

이렇게 얻어낸 Method를 가지고 `ExceptionHandlerExceptionResolver`가 invoke한다. (==GlobalExceptionHandler 클래스의 handleKthException5메서드가 실행된다.)

<img width="872" alt="Untitled 18" src="https://github.com/johan1103/be-was/assets/71641610/c318b6f8-354b-450d-9e40-c6747aea5faa">

<img width="873" alt="Untitled 19" src="https://github.com/johan1103/be-was/assets/71641610/1c35842e-3a2c-48ca-a47f-8752fa9b916c">


마지막으로 `ExceptionHandler`는 `ExceptionHandling`이 가능한 메서드를 실행한 후 응답값을 `ModelAndView`에 담아서 return한다. `DispatcherServlet`은 받은 `ModelAndView`를 토대로 Http응답을 구성한다.

<img width="777" alt="Untitled 20" src="https://github.com/johan1103/be-was/assets/71641610/1a09af0b-0994-4062-9a69-0ad308d1c2e1">
