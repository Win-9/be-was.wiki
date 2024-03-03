### try-catch-finally


Java7 이전에는 close를 호출하기 위해서 try-catch-finally를 이용해서 Null 검사와 함께 직접 호출해야 했다.

하지만 이런 방식에는 문제점은 다음과 같다.

* 자원 반납에 의해 코드가 복잡해진다.
* 작업이 번거롭다.
* 실수로 자원을 반환하지 못하는 경우가 발생한다.
* 오류 발생시 자원을 반환하지 못하는 경우가 발생할 수 있다.


따라서 이런 단점을 보완하기 위한 `try-with-resources`가 등장하였다.   
AutoCloseable 인터페이스를 구현하고 있는 자원에 대해 적용할 수 있는 문법으로, 자원을 자동으로 반납해주는 문법이다.

기존 Closeable에 부모 인터페이스로 AutoCloseable을 추가했기 때문에 하위 호환성을 완벽히 지원합니다.

`try-with-resources`를 사용면 위의 `try-catch-finally`의 단점을 완벽하게 보완할 수 있다.   

