# WAS 구현

여러가지 요구사항이 있고 가이드라인과도 같은 요구사항을 따라가며 자기주도적인 학습을 했습니다.
직접 서버 구성에 필요한 요소와 코드를 작성하는 방법들을 알 수 있었습니다.

# Step 1,2,3

학습 가이드에는 step1, step2, step3의 단계로 나뉘어져 있습니다.
해당 단계를 따라가면서 학습을 진행했지만, 모든 단계의 학습 내용을 전부 정리하기 보다는 과제를 수행하면서 궁금해서 집중적으로 학습한 부분들을 위주로 기록했습니다.

* 🎲 [WAS 구현(Connector 이후)](https://github.com/johan1103/be-was/wiki/WAS-%EA%B5%AC%ED%98%84(Connector-%EC%9D%B4%ED%9B%84))

  서비스 로직을 새로 작성하는 입장에서 확보할 수 있는 확장성이 중요하다고 생각했습니다. SpringBoot MVC는 사용자가 DispatcherServlet ~ Controller 사이의 로직을 고치지 않고도 자유롭게 Controller들을 생성할 수 있기 때문에 SpringBoot MVC가 확장성을 확보하는 방식을 공부해보며 진행했습니다.

* 🦘 [SpringBoot MVC에서의 ExceptionHandling](https://github.com/johan1103/be-was/wiki/SpringMVC%EC%97%90%EC%84%9C%EC%9D%98-ExceptionHandling)

  SpringBoot는 Controller뿐 만이 아니라 Exception을 핸들링 하는 방식도 유연한 확장 방식을 제공하고 있습니다. SpringBoot MVC는 Exception을 어떻게 일괄적으로 처리할 수 있었는지 알아보았습니다.

* 🍡 [ExceptionHandling 구현하기](https://github.com/johan1103/be-was/wiki/ExceptionHandler-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)

  앞서 공부한 내용을 참고해서 직접 ExceptionHandler를 구현해보았습니다. 이번에도 최대한 확장성을 확보하는 방향으로 구현을 시도했습니다.
