ch04-jpa-start2를 실행하면 hibernate가 자동으로 생성된 sql을 출력하는 것을 알 수 있다.

이때 sql을 보면 ? 가 나오는데, 이 ? 에 어떤 값이 들어가는지 궁금할 수 있을 듯 하다.
로그를 봤을 때 ? 에 어떤 값이 들어가는지 알고 싶다면 다음과 같이 작업을 하자.

ch04-jpa-start2/pom.xml 파일에 다음의 내용을 추가한다.

```
	<dependencies>
......
		<!-- slf4j-log4j -->
		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-log4j12</artifactId>
			<version>1.6.1</version>
		</dependency>
	</dependencies>
```

ch04-jpa-start2/src/main/resources 폴더에 log4j.properties 라는 파일을 하나 생성한다.
들어갈 내용은 아래와 같다.

```
# Direct log messages to stdout
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{ABSOLUTE} %5p %c{1}:%L - %m%n

# Root logger option
log4j.rootLogger=INFO, stdout

# Hibernate logging options (INFO only shows startup messages)
log4j.logger.org.hibernate=INFO

# Log JDBC bind parameter runtime arguments
log4j.logger.org.hibernate.type=trace
```


이제 JpaMain을 실행한다. 실행하면 로그에 다음과 같은 형태로 나오는 것을 볼 수 있다.

```
Hibernate: 
    /* update
        jpabook.start.Member */ update
            MEMBER 
        set
            age=?,
            createdDate=?,
            description=?,
            lastModifiedDate=?,
            roleType=?,
            NAME=? 
        where
            ID=?
10:19:04,488 TRACE BasicBinder:81 - binding parameter [1] as [INTEGER] - [20]
10:19:04,488 TRACE BasicBinder:69 - binding parameter [2] as [TIMESTAMP] - [null]
10:19:04,489 TRACE BasicBinder:69 - binding parameter [3] as [CLOB] - [null]
10:19:04,489 TRACE BasicBinder:69 - binding parameter [4] as [TIMESTAMP] - [null]
10:19:04,489 TRACE EnumType:349 - Binding null to parameter: [5]
10:19:04,489 TRACE BasicBinder:81 - binding parameter [6] as [VARCHAR] - [지한]
10:19:04,489 TRACE BasicBinder:81 - binding parameter [7] as [VARCHAR] - [id1]
```

binding parameter [1] 이라는 것은 첫번째 물음표라는 것을 뜻한다. 그 첫번째 물음표에 INTEGER값으로 20이 들어가는 것을 알 수 있다.

로그가 길어지는 단점이 있지만, 로그를 확인하면서 공부하는 것이 좀더 편할 것이라는 생각이 든다.