Run-Together 프로젝트에서는 Log4j2를 선택하여 사용하기로 결정했습니다. Log4j2를 선택한 이유한 이유는 다음과 같습니다:

### 1. 충분한 성능
Log4j2는 Logback 보다 멀티스레드 환경에서 더 좋은 성능을 보여줍니다. Logback으로도 현재 프로젝트에서 충분하므로, Log4j2를 사용해도 문제가 없을 것이라고 생각했습니다.

### 2. 유연한 설정 관리
로그 포맷이나 설정들을 유연하게 설정할 수 있어 JSON 형식으로 로그를 출력하고, 로그단계 별로 설정을 다르게 해야하는 요구사항을 충분히 충족할 수 있습니다.

### 3. Spring Boot와의 호환성
Spring Boot에서 Logback과 다르게 Log4j2는 라이브러리 추가가 필요하지만, `org.springframework.boot:spring-boot-starter-log4j2`를 통해 Spring Boot에서 변경할 수 있도록 제공해주어 설정 과정의 복잡성을 최소화 할 수 있어 변경에 대한 부담이 없었습니다.