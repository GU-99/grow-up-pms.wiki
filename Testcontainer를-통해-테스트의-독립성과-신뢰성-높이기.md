# 개요
`Testcontainers` 라이브러리는 도커(docker) 컨테이너 내에서 실행되는 서비스를 관리하는 기능을 제공한다. JUnit과 통합될 수 있어서 테스트가 실행되기 전에 컨테이너를 시작하는 테스트 클래스를 작성할 수 있다. Testcontainers는 MySQL, MongoDB, Cassandra 등과 같은 백엔드 서비스와 통신하는 통합 테스트를 작성할 때 특히 유용하게 사용할 수 있다.

Testcontainers를 사용하면 테스트 시에 DB 컨테이너를 자동으로 띄워주고 테스트를 종료하면 컨테이너도 같이 종료시켜주는 역할을 한다.

# 스프링 부트와의 통합
Testcontainers는 아래와 같이 Spring Boot 테스트에서 사용할 수 있다. 아래의 경우에는 테스트가 실행되기 전에 Neo4j를 실행하는 Docker 컨테이너가 시작된다.

```java
@Testcontainers
@SpringBootTest
class MyIntegrationTests {

	@Container
	// static으로 생성해야 매 테스트 마다 컨테이너가 새로 시작하지 않는다.
	static Neo4jContainer<?> neo4j = new Neo4jContainer<>("neo4j:5");

	@Test
	void myTest() {
		// ...
	}

}
```

## 서비스 연결
여기서 서비스 연결이란 원격 서비스에 대한 연결을 의미한다. Testcontainers를 사용할 때, 테스트 클래스에서 컨테이너 필드를 애노테이션을 통해 실행 중인 서비스의 연결 세부 정보를 자동으로 생성할 수 있다.

```java
@Testcontainers
@SpringBootTest
class MyIntegrationTests {

    @Container
    @ServiceConnection
    static Neo4jContainer<?> neo4j = new Neo4jContainer<>("neo4j:5");

    @Test
    void myTest() {
        // ...
    }
}
```

위의 설정 덕분에 `@ServiceConnection`을 사용하여 애플리케이션의 Neo4j 관련 빈이 Testcontainers에서 관리하는 도커 컨테이너 내에서 실행 중인 Neo4j와 통신할 수 있다. 이 애노테이션은 `Neo4jConnectionDetails` 빈을 자동으로 정의하고, 이를 Neo4j 자동 구성에서 사용해서 모든 연결 관련 구성 속성을 무시하는 방식으로 이루어진다.

Testcontainers와 서비스 연결을 사용하려면 `spring-boot-testcontainers` 모듈을 테스트 종속성으로 추가해야 한다. 아래와 같은 서비스 연결 팩토리가 `spring-boot-testcontainers`에 포함되어 있다. 자세한 내용은 [문서](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html#testing.testcontainers.service-connections)를 확인하자.

| 연결 세부 정보                       | 매칭 기준                                                                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| ActiveMQConnectionDetails      | “symptoma/activemq” 또는 ActiveMQContainer 이름을 가진 컨테이너                                                  |
| ElasticsearchConnectionDetails | ElasticsearchContainer 타입의 컨테이너                                                                       |
| JdbcConnectionDetails          | JdbcDatabaseContainer 타입의 컨테이너                                                                        |
| FlywayConnectionDetails        | JdbcDatabaseContainer 타입의 컨테이너                                                                        |
| KafkaConnectionDetails         | org.testcontainers.containers.KafkaContainer 혹은 RedpandaContainer 타입의 컨테이너                            |
| MongoConnectionDetails         | MongoDBContainer 타입의 컨테이너                                                                             |
| R2dbcConnectionDetails         | MariaDBContainer, MSSQLServerContainer, MySQLContainer, OracleContainer, PostgreSQLContainer 타입의 컨테이너 |
| RabbitConnectionDetails        | RabbitMQContainer 타입의 컨테이너                                                                            |
| RedisConnectionDetails         | “redis” 이름을 가진 컨테이너                                                                                   |

## 종속성 추가
관련 종속성은 필요하다면 [메이븐 리포지토리](https://mvnrepository.com/artifact/org.testcontainers)에서 확인할 수 있다.

```groovy
dependencies {
	testImplementation 'org.testcontainers:junit-jupiter'
	testImplementation 'org.testcontainers:mariadb'
}
```

## 스키마 생성 스크립트 추가
H2와 같은 인메모리 DB를 사용하지 않기 때문에 어떤 방법으로는 데이터베이스 테이블을 생성해야 한다. 권장하는 접근 방식은 Flyway나 Liquibase 같은 데이터베이스 마이그레이션 툴을 사용하는 것이지만, 여기에서는 스프링 부트에서 제공하는 간단한 스키마 초기화 지원을 사용하도록 하자.

```sql
create table if not exists customers (
    id bigint auto_increment not null,
    name varchar(255) not null,
    email varchar(255) not null,
    primary key (id),
    unique key unique_email (email)
);
```

`src/main/resources` 디렉토리 아래에 위와 같은 내용으로 schema.sql을 만들자. 그리고 스키마 초기화를 활성화하기 위해서 `src/main/resources/application.yml` 파일에 아래와 같이 속성을 추가해주면 된다.

```yaml
# 스프링의 경우 내장 DB에 대해서는 스크립트 기반의 초기화를 기본적으로 실행하지만, 내장 DB가 아닌 경우(MySQL, PostgreSQL 등) 아래 옵션을 활성화해야 한다.
spring:
	sql:
		init:
			mode: always
	# Hibernate의 ddl-auto와 같이 사용하게 되면 schema.sql가 먼저 실행이 되는데 만약 ddl-auto가 먼저 실행되게 하려면 아래 설정을 추가하면 된다.
	jpa:
		defer-datasource-initalization: true
```

## JUnit 5와의 통합
`@Testcontainers` 애노테이션은 `@Container` 애노테이션이 적용된 모든 필드를 찾아서 해당 컨테이너의 생명 주기 메서드를 호출한다. 정적 필드로 선언된 컨테이너는 테스트 메서드 간에 공유된다. 해당 컨테이너는 모든 테스트 메서드가 시작되기 전에 한 번만 시작되고, 마지막 테스트 메서드가 실행된 후에 중지된다. 인스턴스 필드로 선언된 컨테이너는 각 테스트 메서드마다 시작되고 중지되므로 주의가 필요하다.

```java
@Testcontainers
class MixedLifecycleTests {
    // 테스트 메서드 간에 공유된다.
    @Container
    private static final MySQLContainer MY_SQL_CONTAINER = new MySQLContainer();

    // 각 테스트 메서드 전에 시작되고 후에 중지된다.
    @Container
    private PostgreSQLContainer postgresqlContainer = new PostgreSQLContainer()
        .withDatabaseName("foo")
        .withUsername("foo")
        .withPassword("secret");

    @Test
    void test() {
        assertThat(MY_SQL_CONTAINER.isRunning()).isTrue();
        assertThat(postgresqlContainer.isRunning()).isTrue();
    }
}
```

## 좀 더 빠르게 실행하기
현재는 모든 테스트 메서드가 실행되기 전에 도커 컨테이너가 올라올 때까지 대기하는 시간이 있어서 다소 느리게 느껴질 수 있다. 여기서 어떻게 개선시킬 수 있을까?

### 재사용 가능한 컨테이너
이 기능은 실험적 기능이고, 이 컨테이너는 모든 테스트가 완료된 후에도 내려가지 않는다. 즉, 컨테이너를 계속 실행 상태로 유지하고 동일한 컨테이너 설정으로 다음 테스트 실행 시에 이를 재사용하는 것이다.

>[!WARNING] 주의
>재사용 가능한 컨테이너는 CI 사용에는 적합하지 않고, 실험적인 기능이기 때문에 모든 Testcontainers 기능이 완전하게 동작하지 않을 수도 있다(예: 리소스 정리 혹은 네트워킹 등).
>
>도커를 보면 `testcontainers/ryuk`라는 이미지도 보일텐데, [개발자](https://github.com/testcontainers/testcontainers-java/issues/5364)가 말하기를 이 ryuk는 리소스를 정리하는 역할을 하고, 테스트 후에 남아있는 좀비 컨테이너(혹은 기타 리소스)가 없도록 보장하는 역할을 하고 있다. 현재는 재사용 모드를 이 메커니즘을 비활성화하는 것으로 구현하고 있으며, 로컬 머신에서 TDD와 같이 반복적으로 테스트를 빠르게 수행하는 워크플로우를 위해 설계되었다. 이는 CI 사용을 의도한 것이 아니며, 향후에는 이런 메커니즘을 더 개선하고 스마트하게 만들 수 있겠지만 현재로서는 이에 집중할 계획이 없다고 한다.

활성화 하는 방법은 `TESTCONTAINERS_REUSE_ENABLE=true` 환경 변수를 추가하거나 `~/.testcontainers.properties`에 `testcontainers.reuse.enable=true`를 추가하는 것이다. 그리고 아래와 같이 `withReuse()` 메서드를 통해 컨테이너를 재사용하도록 지정해야 한다.

```java
// 라이프 사이클을 수동으로 관리하기 위해 @Container는 제거한다.
private final static MariaDBContainer<?> mariaDb = new MariaDBContainer<>("mariadb:latest")
		.withReuse(true);

// 수동으로 start() 메서드를 호출하여 컨테이너를 시작한다.
@BeforeAll
static void startDbContainer() {
	mariaDb.start();
}
```

실행하면 아래와 같이 컨테이너를 재사용하고 있다는 로그를 볼 수 있다.

```log
20:10:59.750 [Test worker] INFO tc.mariadb:latest -- Creating container for image: mariadb:latest
20:10:59.840 [Test worker] INFO tc.mariadb:latest -- Reusing container with ID: 136db9788a8c6e874c8644684b8816111e76de4762fe78bfe83e7b3b8e72e3ab and hash: 0c5ffcbded83b4a30c9b9a2d6bc99f7475703602
20:10:59.841 [Test worker] INFO tc.mariadb:latest -- Reusing existing container (136db9788a8c6e874c8644684b8816111e76de4762fe78bfe83e7b3b8e72e3ab) and not creating a new one
```

테스트가 모두 끝난 후에 실행 중인 컨테이너를 확인해보면 종료되지 않고 계속 올라와 있는 것을 볼 수 있다. 이 컨테이너는 개발자가 수동으로 중지시켜야 한다는 점을 잊지 말자.

#test #spring-boot 