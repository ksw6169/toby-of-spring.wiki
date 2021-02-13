<br>

## 애노테이션 트랜잭션 속성과 포인트컷
- 클래스나 메소드에 따라 세밀하게 튜닝된 트랜잭션 속성을 적용해야 하는 경우에 메소드 이름 패턴을 이용해 일괄적으로 트랜잭션을 적용하는 방법은 적합하지 않다. 
- 대신에 스프링이 제공하는 다른 방법을 이용할 수 있는데 설정파일에서 패턴으로 분류 가능한 그룹을 만들어서 일괄적으로 속성을 부여하는 대신에 **직접 타깃에 트랜잭션 속성정보를 가진 애노테이션을 지정**하는 방법이다. 

<br>

## @Transactional
- 애노테이션을 사용할 대상을 지정한다. 여기서는 메소드와 타입(클래스, 인터페이스)처럼 한 개 이상의 대상을 지정할 수 있다.

```java
@Target({ElementType.TYPE, ElementType.METHOD})
```

- 애노테이션 정보가 언제까지 유지되는지를 지정한다. 이렇게 설정하면 런타임 때도 애노테이션 정보를 리플렉션을 통해 얻을 수 있다.

```java
@Retention(RetentionPolicy.RUNTIME)
```

- 상속을 통해서도 애노테이션 정보를 얻을 수 있게 한다.

```java
@Inherited
```

- 트랜잭션 속성의 모든 항목을 애노테이션의 엘리먼트로 지정할 수 있다. 디폴트 값이 설정되어 있으므로 모두 생략 가능하다.

```java
public @interface Transactional {
    @AliasFor("transactionManager")
    String value() default "";
    @AliasFor("value")
    String transactionManager() default "";
    Propagation propagation() default Propagation.REQUIRED;
    Isolation isolation() default Isolation.DEFAULT;
    int timeout() default -1;
    boolean readOnly() default false;
    Class<? extends Throwable>[] rollbackFor() default {};
    String[] rollbackForClassName() default {};
    Class<? extends Throwable>[] noRollbackFor() default {};
    String[] noRollbackForClassName() default {};
}
```

- `@Transactional` 애노테이션을 트랜잭션 속성정보로 사용하도록 지정하면 스프링은 `@Transactional` 이 부여된 모든 오브젝트를 자동으로 타깃 오브젝트로 인식한다.
- 이때 포인트컷은 `TransactionAttributeSourcePointcut` 이 사용되는데 `@Transactional` 애노테이션이 부여된 모든 빈 오브젝트를 찾아서 포인트컷의 선정 결과로 돌려준다. `@Transactional` 은 기본적으로 트랜잭션 속성을 정의하는 것이지만, 동시에 포인트컷의 자동등록에도 사용된다.

<br>

## 트랜잭션 속성을 이용하는 포인트컷
- `TransactionInterceptor` 는 메소드 이름 패턴을 통해 부여되는 일괄적인 트랜잭션 속성 정보 대신에 `@Transactional` 애노테이션 엘리먼트의 트랜잭션 속성을 가져오는 `AnnotationTransactionAttributeSource` 를 사용한다.
- `@Transactional` 은 메소드마다 다르게 설정할 수도 있으므로 매우 유연한 트랜잭션 속성 설정이 가능하다.

<br>

## 대체(fallback) 정책
- 스프링은 `@Transactional` 을 적용할 때 4단계의 대체(fallback) 정책을 이용해 트랜잭션을 적용 한다. 타깃 메소드 - 타깃 클래스 - 선언 메소드 - 선언 타입(클래스, 인터페이스)의 순서로 `@Transactional` 이 적용됐는지 차례로 확인하고, 가장 먼저 발견되는 속성정보를 사용한다.
- 가장 먼저 타깃 메소드에 `@Transactional` 이 있는지 확인하고, 있다면 이를 속성으로 사용한다. 그리고 없으면 다음 대체 후보인 타깃 클래스에 부여된 `@Transactional` 을 확인한다. 이런 식으로 메소드가 선언된 타입까지 단계적으로 확인해서 발견되면 적용하고, 발견되지 않으면 해당 메소드는 트랜잭션 적용 대상이 아니라고 판단한다.

```java
/**
 * @Transactional 대체 정책의 예
 * [1] ~ [4] 순으로 @Transactional 애노테이션을 확인한다.
 */
[4]
public interface Service {
  [3]
  void method1();
}

[2]
public class ServiceImpl implements Service {
  [1]
  public void method1() { }
}
```

- `@Transactional` 을 사용하면 대체 정책을 잘 활용해서 애노테이션 자체는 최소한으로 사용하면서도 세밀한 제어가 가능하다.
- 기본적으로는 `@Transactional` 을 타입 레벨에 정의하고, 공통 속성을 따르지 않는 메소드에 대해서만 메소드 레벨에 다시 `@Transactional` 을 사용하는 식으로 적용하는 것이 좋다.
- 하지만 인터페이스를 사용하는 프록시 방식의 AOP가 아닌 방식으로 트랜잭션을 적용하면 인터페이스에 정의한 `@Transactional` 은 무시되기 때문에 안전하게 타깃 클래스에 사용하는 것이 좋다.

```java
/**
 * 예제 - @Transactional 애노테이션을 이용한 속성 부여
 */
@Transactional
public interface UserService {
	// @Transactional이 없으므로 대체 정책에 따라 타입 레벨에 부여된 디폴트 속성이 적용된다. 
	void add(User user);
	void deleteAll();
	void update(User user);
	void upgradeLevels();

	@Transactional(readOnly=true)
	User get(String id);
	
	// 같은 트랜잭션 속성을 가졌어도 메소드 레벨에 부여될 때는 메소드마다 반복될 수밖에 없다.
	@Transactional(readOnly=true)
	List<User> getAll();
}
```

<br>

## 선언적 트랜잭션과 트랜잭션 전파 속성
- AOP를 이용해 코드 외부에서 트랜잭션의 기능을 부여해주고 속성을 지정할 수 있게 하는 방법을  `선언적 트랜잭션(declarative transaction)` 이라고 한다.
- 반대로 TransactionTemplate이나 개별 데이터 기술의 트랜잭션 API를 사용해 직접 코드 안에서 사용하는 방법은 `프로그램에 의한 트랜잭션(Programmatic transaction)` 이라고 한다.
- 스프링은 위 두 가지 방식을 모두 지원하며, 특별한 경우가 아니라면 선언적 트랜잭션 방식을 사용하는 것이 바람직하다.

<br>

## 트랜잭션 테스트
- `DataSourceTransactionManager` 를 이용해 트랜잭션 관련 기능을 테스트해볼 수 있다.

```java
@Configuration
public class DatabaseConfig {
    @Bean
    public DataSourceTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

```java
...

@Autowired
private PlatformTransactionManager transactionManager;

...

/**
 * 트랜잭션 동기화 테스트(앞서 시작한 트랜잭션에 해당 메소드가 참여하여 돌아가는지 확인)
 */
@Test
void transactionSync() {
	DefaultTransactionDefinition txDefinition = new DefaultTransactionDefinition();
	txDefinition.setReadOnly(true);
	TransactionStatus txStatus = transactionManager.getTransaction(txDefinition);

	userDao.deleteAll();
}

/**
 * 트랜잭션 롤백 테스트
 */
@Test
void transactionRollback() {
	userDao.deleteAll();
  assertEquals(0, userDao.getCount());

  // 트랜잭션 정의는 기본 값을 사용한다.
  DefaultTransactionDefinition txDefinition = new DefaultTransactionDefinition();

  // 트랜잭션 매니저에게 트랜잭션을 요청한다. 기존에 시작된 트랜잭션이 없으니 새로운 트랜잭션을 시작시키고 트랜잭션 정보를 돌려준다.
  // 동시에 만들어진 트랜잭션을 다른 곳에서도 사용할 수 있도록 동기화한다.
  TransactionStatus txStatus = transactionManager.getTransaction(txDefinition);

  userService.add(users.get(0));
  userService.add(users.get(1));
  assertEquals(2, userDao.getCount());

  // 강제로 롤백한다 트랜잭션 시작 전 상태로 돌아가야 한다.
  transactionManager.rollback(txStatus);

  // add()의 작업이 취소되고 트랜잭션 시작 이전의 상태임을 확인할 수 있다.
  assertEquals(0, userDao.getCount());
}
```

- 롤백 테스트는 테스트 내의 모든 DB 작업을 하나의 트랜잭션 안에서 동작하게 하고 테스트가 끝나면 무조건 롤백해버리는 테스트를 말한다.
- 롤백 테스트는 DB 작업이 포함된 테스트가 수행되도 DB에 영향을 주지 않기 때문에 매우 유용하다.

```java
@Test
void transactionSync() {
  DefaultTransactionDefinition txDefinition = new DefaultTransactionDefinition();
	TransactionStatus txStatus = transactionManager.getTransaction(txDefinition);

  try {
	  // 테스트 코드 상의 모든 작업을 하나의 트랜잭션으로 통합한다.
    userDao.deleteAll();
    userDao.add(users.get(0));
    userDao.add(users.get(1));
  } finally {
	  // 테스트 결과가 어떻든 상관없이 테스트가 끝나면 무조건 롤백한다. 
    // 테스트 중에 발생했던 DB의 변경 사항은 모두 이전 상태로 복구한다.
    transactionManager.rollback(txStatus);
  }
}
```

<br>

## 테스트를 위한 트랜잭션 애노테이션

`@Transactional`
- `@Transactional` 애노테이션을 테스트 클래스와 메소드에도 적용할 수 있다. (앞서 사용했던 트랜잭션 매니저를 사용한 코드들을 애노테이션으로 대체할 수 있음)
- 테스트 클래스, 메소드 레벨에 `@Transactional` 애노테이션을 사용하면 테스트 실행 전에 새로운 트랜잭션 하나를 만들어주고, 예외가 발생하지 않고 테스트가 종료되면, 트랜잭션을 커밋해준다.

```java
@Test
@Transactional
public void transactionSync() {
	userService.deleteAll();
	userService.add(users.get(0));
	userService.add(users.get(1));
}
```

<br>

`@Rollback`
- 테스트에 적용된 `@Transactional` 은 기본적으로 트랜잭션을 강제 롤백시키도록 설정되어 있다.
- 테스트 코드 종료 이후에 강제 롤백을 원하지 않는다면 `@Rollback` 을 사용하면 된다. 이 애노테이션은 롤백 여부를 지정하는 값을 가지고 있는데, default가 true이므로 강제 롤백을 원하지 않는다면 `@Rollback(false)` 와 같이 사용하면 된다.
- 테스트 메소드 레벨에만 적용 가능하다.

<br>

`@TransactionConfiguration`
- `@Rollback` 은 테스트 메소드 레벨에만 적용 가능하므로 테스트 클래스 전체에 걸쳐 모든 트랜잭션이 롤백되지 않고 커밋되게 하려면 클래스 레벨에 적용할 수 있는 `@TransactionConfiguration` 을 사용하면 된다.

```java
@Transactional
@TransactionConfiguration(defaultRollback=false)
public class UserServiceTest {
	
  // 테스트 메소드 중에서 롤백을 적용하고 싶은 메소드에만 @Rollback 사용
  @Test
	@Rollback
	public void add() throws SQLException { ... }
}
```

<br>

`@NotTransactional` 과 `Propagation.NEVER`
- `@NotTransactional` 을 테스트 메소드 레벨에 부여하면 클래스 레벨의 `@Transactional` 설정을 무시하고, 트랜잭션을 시작하지 않은 채로 테스트를 진행한다. (Spring 3.0부터 deprecated 설정되었으므로 사용하지 말 것)
- 이 대신에 `@Transactional` 의 트랜잭션 전파 속성 중 `Propagation.NEVER` 를 사용하면 `@NotTransactional` 과 마찬가지로 트랜잭션이 시작되지 않는다.

<br>

## 효과적인 DB 테스트
- 고립된 상태에서 테스트를 진행하는 단위 테스트와 외부 리소스, 여러 계층의 클래스가 참여하는 통합 테스트는 아예 클래스를 구분해서 따로 만드는 게 좋다.
- DB가 사용되는 통합 테스트를 별도의 클래스로 만들어둔다면 기본적으로 클래스 레벨에 `@Transactional` 을 부여해 롤백 테스트로 만드는게 좋다. 테스트 사이에 서로 영향을 주지 않아 각각의 테스트를 독립된 테스트로 만들기가 편해지기 때문이다.