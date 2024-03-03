## Test

### TDD Test

Test Driven Development의 약자로 테스트 주도 개발을 뜻한다. 비즈니스 로직을 먼저 구현하고 단위테스트를 작성하면 코드설계, 모듈들 간의 의존성 등등에서 여러가지 문제저이 발생하여 유지보수가 힘들어진다. 이를 테스트를 먼저 작성하여 좋은 코드를 만들 수 있도록 하는 것이 TDD이다.

- TDD와 단위테스트를 혼동하는 경우가 있는데, TDD의 결과물이 단위테스트이고 TDD와 단위테스트는 목적이 다르다.
    
    
- 오직 자동화된 테스트가 실패할 경우에만 새로운 코드를 작성한다.
- 중복을 제거한다.

<img width="407" alt="image" src="https://github.com/Win-9/be-was/assets/80390524/1f2fdfb2-b761-4044-8e48-525aff1ffc9a">    


1. 먼저 실패하는 테스트코드를 작성한다(RED)
    1. 테스트코드를 돌려 실패가 뜨는 것을 확인한다.

2. 테스트코드를 성공하기 위한 실제 코드를 작성한다.(GREEN)
    1. 좋은 코드를 고민할 필요 없이 테스트가 통과하기만 하면 된다.

3. 중복 코드 제거, 리펙토링을 수행한다.(BLUE)
    1. 이 단계에서 리팩토링으로 중복을 제거한다.

4. 위 방법을 반복한다.

유닛 단위로 테스트를 하려면 유닛간의 종속성을 끊어낼 수 있도록 설계되어야 하기 때문에 테스트 케이스를 먼저 정의하는 것이 좋다.   
결국 단위테스트 작성을 통해 자연스레 커플링이 약한 좋은 설계를 얻어낼 수 있는 것이다.

그러나 실제 개발 단계에서 TDD가 의도대로 이루어지는 것은 힘들다. TC 유지보수, 일정 관리 관점에서 리소스 부담이 매우 크기 때문이다.    
테스트를 창작하고 고민하는 것은 모두 비용이므로 이러한 비용을 줄이기 위하여 BDD를 수행한다.   


### BDD Test

Behaviour Driven Development으로 시스템 동작 행위를 기반으로 한다. 이는 TDD에서 파생된 개발 방법론이다.

코드 작성 전 수행할 행위에 대한 명세를 작성하는 것은 매우 좋은 습관이다. 아직 존재하지 않는 코드에 대해 테스트를 작성하기 보다    
행위에 대한 명세를 작성하는 것이 직관적으로 이해가 쉽기때문에 BDD의 핵심이 된다.

비 기술적 언어를 사용하여 고객과 개발자의 관점에서 시스템이 어떻게 작동해야 하는지 초점을 맞춘다.   

테스트 수행시 아래와 같은 디자인 패턴을 따른다.

**Given-When-Then**

- Given

시나리오 진행에 필요한 값을 설정한다. 테스트에서 구체화하고자 하는 행동을 시작하기 전에 테스트 상태를 설명하는 부분

테스트에 사용하는 변수, 입력 값, Mock 객체를 정의하는 부분도 이에 포함된다.    
특히, When이라는 메소드도 테스트 준비를 위할 수 있으므로 Given에 포함될 수 있다.

- When

시나리오를 진행하는데 필요한 조건을 명시한다. 그리고 실제로 테스트가 수행되는 부분이다.

- Then

시나리오를 완료했을 때 보장해야 하는 결과를 명시한다.

```java
//given
String name = "americano";
int defaultPrice = 1000;
int expextedPrice = 900;
when(repository.findOne(name)).thenReturn(Coffee.Builder()...))

//when
int actualPrice = service.getDiscountPrice(name);

//when
assertEquals(expextedPrice, actualPrice);
```

**Nested구조**

Junit의 @Nested를 활용하여 결과가 계층적 구조로 나타나고, 한줄로 읽었을 때 자연스러운 구조를 볼 수 있다.   
이는 BDD의 또다른 구조인 Describe-Context-It구조

다른 BDD 패턴인 `Given` - `When` - `Then`과 비슷한 철학을 갖고 있지만 미묘하게 다른 점이 있다.

`Describe` - `Context` - `It` 은 상황을 설명하기보다는 테스트 대상을 주인공 삼아 행동을 더 섬세하게 설명하는 데에 적합하다.

`Describe`, `Context`, `It` 세 단어가 핵심 키워드.   


키워드 | 설명
-- | --
Describe | 설명할 테스트 대상을 명시한다.
Context | 테스트 대상이 놓인 상황을 설명한다.
It | 테스트 대상의 행동을 설명한다.

```java
@Nested
    @DisplayName("ResourceHandler 리소스 요청 메소드")
    class ResourceRequest {

        @Nested
        @DisplayName("존재하는 자원을 요청하면")
        class ExistResource {
            @Test
            @DisplayName("css static 자원을 반환한다.")
            public void cssSourceResolveTest() throws IOException {
                // given
                ResourceDto resourceDto = ResourceDto.of("/css/styles.css");

                // when
                byte[] resource = ResourceHandler.resolveResource(resourceDto);

                // then
                Assertions.assertNotNull(resource);
            }

            @Test
            @DisplayName("html templates 자원을 반환한다")
            public void htmlSourceResolveTest() throws IOException {
                // given
                ResourceDto resourceDto = ResourceDto.of("/index.html");

                // when
                byte[] resource = ResourceHandler.resolveResource(resourceDto);

                // then
                Assertions.assertNotNull(resource);
            }
        }
```

테스트의 결과가 꽤나 보기 좋은 형식으로 나오는 것을 알 수 있었다.

<img width="362" alt="image" src="https://github.com/Win-9/be-was/assets/80390524/6ef081ff-e252-43a3-b8d0-f69b1558adfd">.  


단점으로는 테스트 작성시에 구조가 매우 복잡해졌다. 테스트의 양이 늘어나거나 심화된다면 큰 비용이 있을 것이다.   
따라서 해당 방법으로 테스트를 진행시 외부 Junit의존dlsk mock을 가져와서 사용한다면 이점이 크다고 생각한다.
둘 중 상황에 따라서 더 나은 방법을 사용하는 것이 중요하다.   


---


## Content-Type 헤더

MIME-Type은 데이터 형식을 나타내는 표준이며, Content-Type 헤더는 HTTP 응답에서 MIME-TYPE을 전달하는 역할을 한다.

Content-Type헤더는 현재 request 도는 response의 body에 들어있는 데이터가 어떤 타입인지를 나타낸다. Body에는 단순 텍스트뿐만 아니라 이미지, 영상까지도 모두 담을 수 있다. 이런 데이터 타입 정보가 Content-Type의 헤더에 담겨있다.

**형식(main type / sub type)**

1. Text인 경우
- 일반 텍스트 : text/plain
- CSS 코드 : text/css
- HTML 코드 : text/html
- JavaScript 코드 : text/javascript

1. 주 타입이 image인 경우(이미지)
- image/bmp : bmp 이미지
- image/gif : gif 이미지
- image/png : png 이미지

1. 주 타입이 audio인 경우(오디오)
- audio/mp4 : mp4 오디오
- audio/ogg : ogg 오디오

1. 주 타입이 video인 경우(비디오)
- video/mp4 : mp4 비디오
- video/H264 : H264 비디오

위의 타입에 속하지 않은 경우는 application이라고 한다.

1. 주 타입이 application인 경우
- application/json : JSON 데이터
- application/octet-stream : 확인되지 않은 바이너리 파일 ...

### MIME-Type

**Internet media type as defined by Multipurpose Internet Mail Extensions**

전자우편을 위한 인터넷 표준 포멧이다. binary-data를 ASCII 텍스트 형식으로 인코딩하기 위한 방법을 정의한다. MIME 표준에 정의된 Content-Type들은 HTTP 통신에서 전송 데이터를 표현할때도 사용된다.

type/subType으로 구분하며, 개별 혹은 멀티파트 타입이 될 수 있다.

**개별파트**

- text - 텍스트를 포함한 모든 문서
- image - 모든 종류의 이미지
- audio - 모든 종류의 오디오 파일
- video - 모든 종류의 비디오 파일
- application - 모든 종류의 바이너리 데이터
- text/plain - 서브타입이 없는 텍스트 파일을 위한 기본 값, 서브타입이 있는 파일은 서브타입이 명시되어야 이를 감지할 수 있다.
- application/octet-stream - 서브타입이 없는 바이너리 데이터의 값, 알려지지 않은 파일 타입은 이 타입을 사용해야 한다, 웹 브라우저가 실행여부를 묻기도 하는데 content-Disposition 헤더가 값 attachment와 함께 설정되었고, ‘Save-As’파일을 제안하는지 여부에 따로 브라우저가 이를 다룬다.

**멀티파트 타입**

합성된 문서를 나타내는 방법

- multipart/form-data
    - 서버로 데이터를 보낼 때 사용
    - 브라우저 → 서버로 html form 내용 전송 시 사용가능하다.
    - 경계(이중 대시)로 각 파트를 구별하고, 각 파트는 자체로 객체이며 자신만의 HTTP 헤더 가짐

```bash
Content-Type: multipart/form-data; boundary=aBoundaryString 
(other headers associated with the multipart document as a whole) 
--aBoundaryString Content-Disposition: form-data; name="myFile"; 
filename="img.jpg" Content-Type: image/jpeg (data) --aBoundaryString Content-Disposition: 
form-data; name="myField" --aBoundaryString--
```

- multipart/byteranges
    - 브라우저로 회신하는 부분적인 응답 전송의 context 내에서 사용된다. 206 Partial Content 상태 코드가 전송된 경우, MIME타입은 문서가 각각의 요청된 범위 중 하나인 몇 가지 파트로 구성되어 있음을 알리기 위해 사용된다.
    

### HTTP - GET

GET 메소드는 주로 데이터를 읽거나 검색할 대 사용되는 메소드이다. 요청이 성공적으로 이루어지면 XML 혹은 JSON과 함께 200응답 코드를 리턴한다. 에러 발생시 주로 404 또는 400 에러가 발생한다.

- HTTP 명세에 의하면 GET 요청은 오로지 데이터를 읽을 때만 사용되고 수정할 때는 사용하지 않는다.
- GET은 멱등성을 띈다. → 호출로 인한 데이터 변형이 되지 않는다.
    - 따라서 데이터 변경 연산에 사용할 수 없다.

데이터를 조회하기 때문에 Body 값과 Content-Type이 비워져있다. 조회할 데이터에 대한 정보를 URL을 통해서 파라미터를 받는 모습을 볼 수 있다. 데이터 조회에 성공한다면 Body값에 데이터를 저장하여 성공 응답을 보낸다.

또한 캐싱이 가능하여 같은 데이터를 한번 더 조회할 경우 저장한 값을 사용하여 조회 속도가 빨라진다.


