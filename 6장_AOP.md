## 개요
- 2021-01-10 ~ 01-16 // 6주차
- 2021-01-17 ~ 01-23 // 7주차
- 6장(401 ~ 429p) // 6주차
- 6장(429 ~ 475p) // 7주차

<br>

## AOP
- IoC/DI, 서비스 추상화와 더불어 스프링의 3대 기반 기술의 하나
- 대표적으로 선언적 트랜잭션 기능에 사용한다.

<br>

## 트랜잭션 경계설정 코드 분리의 장점
트랜잭션 경계 설정과 같은 로직과 비즈니스 로직과 같이 성격다른 로직을 분리하면 얻을 수 있는 장점은 아래와 같다.
- 비즈니스 로직을 작성할 때 트랜잭션과 같은 기술적인 내용은 전혀 신경쓰지 않아도 된다.
- 비즈니스 로직에 대한 테스트를 손쉽게 만들어낼 수 있다.

<br>

## 테스트 대상 오브젝트 고립시키기
- 가장 편하고 좋은 테스트 방법은 가능한 한 작은 단위로 쪼개서 테스트하는 것이다. 하지만, 실전에서는 그렇지 않은 경우가 많다. 테스트 대상은 간단한 기능을 수행하고 있음에도 테스트 대상이 의존하는 오브젝트들이 문제를 일으키면 테스트에 실패하기 때문에 의존하고 있는 오브젝트들의 기능 테스트까지 같이 수행해야되는 경우가 많다.
- 그래서 테스트의 대상이 외부 환경이나 서버, 다른 클래스의 코드에 종속되고 영향을 받지 않도록 고립시킬 필요가 있다. 테스트를 의존 대상으로부터 분리해서 고립시키는 방법은 테스트 대역(Test double)을 사용하는 것이다.
- 테스트 대상 오브젝트가 의존하는 오브젝트들을 테스트 대역으로 만들면, 기존에 의존하고 있던 많은 의존 오브젝트들과의 연결 고리가 없어지게 되므로 테스트 대상에 대한 고립된 테스트가 가능해진다.

<br>

## 테스트 수행 성능의 향상
- 테스트 대상이 의존하는 오브젝트들을 목 오브젝트로 대체하여 고립된 테스트를 진행하면 테스트 수행 성능이 크게 향상될 수 있다.
- 또한, 테스트 대상이 의존하는 오브젝트들이 문제를 일으키는지 확인하지 않아도 되기 때문에 테스트를 단순하게 수행할 수 있다.

<br>

## 단위 테스트와 통합 테스트
- **단위 테스트** : 목 오브젝트 등의 테스트 대역을 이용해 의존 오브젝트나 외부의 리소스를 사용하지 않고 단독으로 테스트가 수행되는 것
- **통합 테스트** : 두 개 이상의 단위가 결합해서 동작하면서 테스트가 수행되는 것

<br>

## 단위 테스트와 통합 테스트 중 어떤 방법을 써야하는가?
단위 테스트와 통합 테스트 중 어떤 방법을 쓸지 결정할 때는 아래의 가이드라인을 검토해볼 수 있다. 
- 항상 단위 테스트를 먼저 고려한다.
- 외부 리소스를 사용해야만 가능한 테스트는 통합 테스트로 만든다.
- 여러 개의 단위가 의존관계를 가지고 동작할 때를 위한 통합 테스트는 필요하다. 단, 단위 테스트를 충분히 거쳤다면 통합 테스트의 부담은 상대적으로 줄어든다.
- 단위 테스트를 만들기가 너무 복잡하다고 판단되는 코드는 처음부터 통합 테스트를 고려해본다. 이 때도 통합 테스트에 참여하는 코드 중에서 가능한 한 많은 부분을 미리 단위 테스트로 검증해두는 게 유리하다.

<br>

## 목 프레임워크
- 단위 테스트를 만들기 위해서는 스텁이나 목 오브젝트의 사용이 필수적이다. 의존관계가 없는 단순한 클래스나 세부 로직을 검증하기 위해 메소드 단위로 테스트할 때가 아니라면, 대부분 의존 오브젝트를 필요로 하는 코드를 테스트하게 되기 때문이다.
- 이 때, 목 오브젝트를 만드는 일은 큰 짐이 되는데 번거로운 목 오브젝트를 편리하게 작성핟조록 도와주는 목 오브젝트 지원 프레임워크가 있다. (`Mockito 프레임워크`)
- `Mockito` 와 같은 목 프레임워크의 특징은 목 클래스를 일일이 준비해둘 필요가 없다. 간단한 메소드 호출만으로 다이나믹하게 특정 인터페이스를 구현한 테스트용 목 오브젝트를 만들 수 있다.

<br>

## 기타
- 인터페이스를 구현할 때 사용하지 않을 메소드라면 `UnsupportedOperationException`을 던지도록 만드는 편이 좋다. 그냥 빈 채로 두거나 null을 리턴하게 해도 문제는 없으나, 실수로 사용될 위험이 있으므로 `UnsupportedOperationException`을 던지게 해서 지원하지 않는 기능이라는 예외가 발생하도록 만들어라.

<br>

---

<br>

## 프록시, 타깃, 프록시 패턴, 데코레이터 패턴
<p align="center"><img src="https://github.com/ksw6169/toby-of-spring/blob/main/image/homework/hw%236/homework%236_1.png"></p>

<br>

## Proxy
- 자신이 클라이언트가 사용하려고 하는 실제 대상인 것처럼 위장해서 클라이언트의 요청을 받아주는 것을 대리자, 대리인과 같은 역할을 한다고 해서 `프록시(Proxy)` 라고 부른다.

<br>

## Target
- Proxy를 통해 최종적으로 요청을 위임받아 처리하는 실제 오브젝트를 `타깃(target)` 또는 `실체(real subject)` 라고 부른다.

<br>

## Proxy의 특징
- 프록시의 특징은 타깃과 같은 인터페이스를 구현했다는 점과 프록시가 타깃을 제어할 수 있는 위치에 있다는 점이다.
- 프록시의 사용 목적은 아래와 같이 분류할 수 있다.
    - 클라이언트가 타깃에 접근하는 방법을 제어하기 위함
    - 타깃에 부가적인 기능을 부여해주기 위함
- 프록시의 기능은 다음 두 가지 기능으로 구성된다.
    - 타깃과 같은 메소드를 구현하고 있다가 메소드가 호출되면 타깃 오브젝트로 위임한다.
    - 지정된 요청에 대해서 부가 기능을 수행한다.

<br>

## Decorator pattern
<p align="center"><img src="https://github.com/ksw6169/toby-of-spring/blob/main/image/homework/hw%236/homework%236_2.png"></p>

- **타깃에 부가적인 기능을 런타임 시에 다이내믹하게 부여하기 위해 프록시를 사용하는 패턴**을 말한다. (다이나믹하게 기능을 부가한다는 의미는 컴파일 시점. 즉 코드상에서는 어떤 방법과 순서로 프록시와 타깃이 연결되어 사용되는지 정해져 있지 않다는 뜻이다.)
- 이 패턴에서는 프록시가 한 개로 제한되지 않으며, 프록시가 직접 타깃을 사용하도록 고정시킬 필요도 없다. 이를 위해 데코레이터 패턴에서는 같은 인터페이스를 구현한 타깃과 여러 개의 프록시를 사용할 수 있다.
- 프록시로서 동작하는 각 데코레이터는 위임하는 대상에도 인터페이스로 접근하기 때문에 자신이 최종 타깃으로 위임하는지, 아니면 다음 단계의 데코레이터 프록시로 위임하는지 알지 못한다. 그래서 데코레이터의 다음 위임 대상은 인터페이스로 선언하고 생성자나 수정자 메소드를 통해 위임 대상을 외부에서 런타임 시에 주입받을 수 있도록 만들어야 한다.
- 런타임 시 다이내믹하게 데코레이터 패턴을 적용하기 위해서는 스프링의 DI를 이용해 데코레이터, 타깃 간 의존 관계를 설정해주면 된다.

<br>

## Proxy pattern
- **여기서 말하는 프록시 패턴은 프록시를 사용하는 방법 중에서 타깃에 대한 접근 방법을 제어하려는 목적을 가진 경우에 사용하는 패턴**을 말한다. 즉, 프록시 패턴은 타깃의 기능을 확장하거나 추가하지 않으며, 대신 클라이언트가 타깃에 접근하는 방식을 변경해준다.
- 프록시 패턴의 적용을 고려할 수 있는 경우는 아래와 같다.
    - 클라이언트에서 타깃 오브젝트에 대한 레퍼런스가 미리 필요한 경우 타깃이 아닌 프록시를 먼저 넘겨줘서 클라이언트에서 선개발이 진행할 수 있도록 하고자 할 때
    - 원격 오브젝트를 이용하는 경우, 원격 오브젝트에 대한 프록시를 만들어두고 클라이언트는 마치 로컬에 존재하는 오브젝트를 쓰는 것처럼 하고자 할 때
    - 특별한 상황에서 타깃에 대한 접근 권한을 제어하고자 할 때

<br>

## Decorator pattern vs Proxy pattern
- 두 패턴은 구조적으로 유사하나, 프록시는 코드에서 자신이 만들거나 접근할 타깃 클래스 정보를 알고 있는 경우가 많다. (생성을 지연하는 프록시의 경우 구체적인 생성 방법을 알아야 하기 때문에 타깃 클래스에 대한 직접적인 정보를 알아야 한다.) 물론 프록시 패턴이라고 하더라도 인터페이스를 통해 위임하도록 만들 수 있다.

<br>

## Dynamic Proxy
- 프록시는 기존 코드에 영향을 주지 않으면서 타깃의 기능을 확장하거나 접근 방법을 제어할 수 있는 유용한 방법이다.
- 하지만 프록시는 일반적으로 만들기가 번거롭다는 단점이 있다.
    - 타깃의 인터페이스를 구현하고 위임하는 코드를 작성하기가 번거롭다.
    - 부가 기능을 수행하는 코드가 중복될 가능성이 많다.
- 이런 문제를 해결하기 위해 JDK에서는 `DynamicProxy`라는 기능을 제공한다.
- 다이내믹 프록시는 리플렉션 기능을 이용해 프록시를 만들어주는데 `Reflection` 은 자바의 코드 자체를 추상화해서 접근하도록 만든 것으로 일일이 프록시 클래스를 정의하지 않고도 몇 가지 API를 이용해 프록시처럼 동작하는 오브젝트를 다이내믹하게 생성할 수 있다.

<br>

## Dynamic Proxy의 동작 방식
<p align="center"><img src="https://github.com/ksw6169/toby-of-spring/blob/main/image/homework/hw%236/homework%236_3.png"></p>

- (1) 런타임 시 클라이언트가 프록시 생성을 요청한다.
- (2) 프록시 팩토리에 의해 프록시 객체를 생성한다.
- (3) 클라이언트가 프록시를 통해 메소드를 호출한다.
- (4) 다이내믹 프록시 오브젝트는 클라이언트의 모든 요청을 리플렉션 정보로 변환해서 `InvocationHandler` 구현체의 `invoke()` 메소드로 전달한다.
- (5) `InvocationHandler` 구현체에 설정한 코드를 수행하고, 타깃에 위임한다.
- (6) 타깃의 기능이 수행되고 결과를 return 한다.

→ 타깃 호출 전에 `InvocationHandler` 에서 부가 기능을 수행하므로 `InvocationHandler` 를 하나의 Proxy라고 봐도 무방해보임

<br>

## Dynamic Proxy 사용 방법
- Dynamic proxy가 인터페이스의 오브젝트는 만들어주지만 프록시로서 필요한 부가 기능을 제공하는 코드는 직접 작성해야 한다. `InvocationHandler` 의 `invoke()` 메소드에 부가 기능을 작성하면 된다.
- Method.invoke() 를 이용해 타깃 오브젝트의 메소드를 호출할 때는 타깃 오브젝트에서 발생하는 예외가 `InvocationTargetException`으로 한 번 포장되서 전달된다. 따라서 일단 `InvocationTargetException`으로 받은 후 `getTargetException()` 메소드로 중첩되어 있는 예외를 가져와야 한다.

```java
@Setter
public class TransactionHandler implements InvocationHandler {
    private Object target;  // 부가 기능을 제공할 타깃 오브젝트. 어떤 타입의 오브젝트에도 적용할 수 있다.
    private PlatformTransactionManager transactionManager;  // 트랜잭션 기능을 제공할 때 필요한 트랜잭션 매니저
    private String pattern;     // 트랜잭션을 적용할 메소드 이름 패턴

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        if (method.getName().startsWith(pattern)) {
            return invokeInTransaction(method, args);
        } else {
            return method.invoke(target, args);
        }
    }

    private Object invokeInTransaction(Method method, Object[] args) throws Throwable {
        TransactionStatus status = this.transactionManager.getTransaction(new DefaultTransactionDefinition());

        try {
            Object ret = method.invoke(target, args);
            this.transactionManager.commit(status);
            return ret;
        } catch (InvocationTargetException e) {
            this.transactionManager.rollback(status);
            throw e.getTargetException();
        }
    }
}
```

- Dynamic proxy 객체는 Proxy 클래스의 `newProxyInstance()` static factory 메소드를 이용해 생성하면 된다.

```java
Hello proxiedHello = (Hello) Proxy.newProxyInstance(
        getClass().getClassLoader(),                // 동적으로 사용되는 다이내믹 프록시 클래스의 로딩에 사용할 클래스 로더(=다이내믹 프록시가 정의되는 클래스 로더 지정)
        new Class[] { Hello.class },                // 구현할 인터페이스
        new UppercaseHandler(new HelloTarget()));   // 부가 기능과 위임 코드를 담은 InvocationHandler
```

- Dynamic Proxy를 적용하면 타깃 인터페이스의 모든 메소드 요청이 하나의 메소드로 집중되므로 중복되는 기능을 효과적으로 제공할 수 있다.
<p align="center"><img src="https://github.com/ksw6169/toby-of-spring/blob/main/image/homework/hw%236/homework%236_4.png"></p>

<br>

## FactoryBean
- Dynamic proxy는 Proxy 클래스의 `newProxyInstance()` 라는 static factory 메소드를 통해서만 만들 수 있고, 내부적으로 다이내믹하게 생성되는 구조이기 때문에 일반적인 스프링의 빈으로는 등록할 방법이 없다.
- 스프링은 클래스 정보를 가지고 디폴트 생성자를 통해 오브젝트를 만드는 방법 외에도 빈을 만들 수 있는 여러가지 방법을 제공한다. 대표적으로 `FactoryBean` 을 이용한 빈 생성 방법을 들 수 있다. 팩토리 빈이란 스프링을 대신해서 오브젝트의 생성로직을 담당하도록 만들어진 특별한 빈을 말한다.
- 팩토리 빈을 만드는 방법에는 여러 가지가 있는데, 가장 간단한 방법은 스프링의 `FactoryBean` 이라는 인터페이스를 구현하는 것이다.

```java
package org.springframework.beans.factory;
...

public interface FactoryBean<T> {
    String OBJECT_TYPE_ATTRIBUTE = "factoryBeanObjectType";

    @Nullable
    T getObject() throws Exception;     // 빈 오브젝트를 생성해서 돌려준다.

    @Nullable
    Class<?> getObjectType();           // 생성되는 오브젝트의 타입을 알려준다.

    default boolean isSingleton() {     // getObject()가 돌려주는 오브젝트가 항상 같은 싱글톤 오브젝트인지 알려준다.
        return true;
    }   
}
```

- `FactoryBean` 인터페이스를 구현한 클래스를 스프링의 빈으로 등록하면 팩토리 빈으로 동작한다.  Spring은 `FactoryBean` 인터페이스를 구현한 클래스가 빈의 클래스로 지정되면 팩토리 빈 클래스의 오브젝트의 `getObject()` 메소드를 이용해 오브젝트를 가져오고 이를 빈 오브젝트로 사용한다. 빈의 클래스로 등록된 팩토리 빈은 빈 오브젝트를 생성하는 과정에서만 사용할 뿐이다. → XML Configuration 방식으로만 가능하며, Java Based Configuration은 링크와 같은 방식으로 사용해야 한다. ([https://www.baeldung.com/spring-factorybean](https://www.baeldung.com/spring-factorybean))

<br>

## 프록시 팩토리 빈 방식의 장점
- 다이내믹 프록시를 생성해주는 팩토리 빈을 사용하는 방법은 여러가지 장점이 있다.
- 대표적인 장점은 한번 부가기능을 가진 프록시를 생성하는 팩토리 빈을 만들어두면 타깃의 타입에 상관없이 재사용할 수 있다는 점이다.

<br>

## 프록시 팩토리 빈 방식의 한계
- 비즈니스 로직을 담은 다수의 클래스의 메소드에 적용할 필요가 있다면 거의 비슷한 프록시 팩토리 빈의 설정이 중복되는 것을 막을 수 없다.
- 하나의 타깃에 여러 개의 부가 기능을 적용하려고 할 때도 문제다.  여러 개의 프록시가 필요하고 프록시를 적용하고자 하는 대상 클래스에 전부 빈 설정을 해줘야되므로 설정이 복잡해질 수 있다.
- 또한 `InvocationHandler`의 오브젝트가 프록시 팩토리의 빈 개수만큼 만들어진다는 점이다. (동일 코드임에도 타깃 오브젝트가 달라지면 새로운 `InvocationHandler` 구현체의 객체를 만들어줘야 한다.)

<br>

## Spring의 프록시 팩토리 빈(ProxyFactoryBean)
- 스프링은 일관된 방법으로 프록시를 만들 수 있도록 프록시 오브젝트를 생성해주는 기술을 추상화한 팩토리 빈인 `ProxyFactoryBean` 을 제공해준다. 생성된 프록시는 스프링의 빈으로 등록되어야 한다.
- 기존에 만들었던 `FactoryBean` 의 구현체와는 다르게 `ProxyFactoryBean`**은 순수하게 프록시를 생성하는 작업만을 담당하고, 프록시를 통해 제공해줄 부가 기능은 별도의 빈에 둘 수 있다.**
- `ProxyFactoryBean` 이 생성하는 프록시에서 사용할 부가기능은 `MethodInterceptor` 인터페이스를 구현해서 만든다. `MethodInterceptor` 는 `InvocationHandler`와 비슷하지만 한 가지 다른 점이 있다. `InvocationHandler` 의 `invoke()` 메소드는 타깃 오브젝트에 대한 정보를 제공하지 않는다. 따라서 타깃은 `InvocationHandler` 를 구현한 클래스가 직접 알고 있어야 한다. 반면에 `MethodInterceptor` 의 `invoke()` 메소드는 `ProxyFactoryBean` 으로부터 타깃 오브젝트에 대한 정보까지도 함께 제공받는다. 그 차이 덕분에 `MethodInterceptor` 는 타깃 오브젝트에 상관없이 독립적으로 만들어질 수 있다. 따라서 `MethodInterceptor` 오브젝트는 타깃이 다른 여러 프록시에서 함께 사용할 수 있고, 싱글톤 빈으로 등록할 수 있다.
- `MethodInterceptor` 로는 메소드 정보와 함께 타깃 오브젝트가 담긴 `MethodInvocation` 오브젝트가 전달된다. `MethodInvocation` 은 타깃 오브젝트의 메소드를 실행할 수 있는 기능(`proceed()`) 이 있기 때문에 `MethodInterceptor` 는 부가 기능을 제공하는데만 집중할 수 있다.

<p align="center"><img src="https://github.com/ksw6169/toby-of-spring/blob/main/image/homework/hw%236/homework%236_5.png"></p>

<br>

## Advice, Pointcut, Advisor
- 스프링에서는 타깃 오브젝트에 부가 기능을 제공하는 오브젝트를 `어드바이스` 라고 부른다.
- 부가 기능(Advice)을 적용할 메소드 선정 알고리즘을 담은 오브젝트를 `포인트컷` 이라고 부른다.
- `어드바이저` =  `포인트컷(메소드 선정 알고리즘)` + `어드바이스(부가기능)`

<br>

## Advisor를 사용하는 이유
- `ProxyFactoryBean` 에 `어드바이스` 와 `포인트컷` 을 함께 등록할 때는 `Advisor` 타입으로 묶어서 `addAdvisor()` 메소드를 호출해야 한다.
- 이유는 `ProxyFactoryBean` 에는 여러 개의 어드바이스와 포인트컷이 추가될 수 있는데 포인트컷과 어드바이스를 따로 등록하면 어떤 포인트컷(메소드 선정)에 대해 어떤 어드바이스(부가기능)를 적용할지 알 수 없기 때문이다.

<br>

## 샘플 코드
- [Git 샘플 코드](https://github.com/ksw6169/toby-of-spring/tree/main/example)

<br>

## 참고 자료
- 토비의 스프링 3.1