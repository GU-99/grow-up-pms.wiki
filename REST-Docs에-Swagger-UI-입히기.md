# REST Docs의 API 명세서가 이쁘지가 않음
늘 `REST Docs`를 쓸때마다 느끼는 거지만 자동으로 생성되는 API 명세가 `Swagger`에 비해서 좀 아쉬운 면이 많다. 뭔가 이를 커스텀할 수 있거나, `Swagger`와 같은 화면을 볼 수 있었으면 좋겠는데 이를 어떻게 개선할 수 있을까?

![image](https://github.com/user-attachments/assets/152dffcf-a188-4420-94e9-0934ea24f14c)

## OpenAPI
OpenAPI는 RESTful API를 정의하고 문서화하기 위한 표준 스펙이다. 예전에는 Swagger 2.0과 같은 이름으로 불렀다가 현재는 메이저 버전이 올라오면서 OpenAPI 3.0 Specification이라고 부른다고 한다. 

>[!INFO]
여담으로, `Swagger`는 2010년대 초에 Tam Wordnik이라는 사람이 개발하기 시작했으며 Wordnik이라는 회사의 자체 API용 UI로 개발되었고, 2015년 초에 SmartBear라는 회사에서 Swagger를 인수했다고 한다.
>
> 그리고 2015년 말에 SmartBear는 리눅스 재단의 후원으로 OpenAPI Initiative에 Swagger를 기부하면서 OpenAPI Specification으로 이름이 변경되었다고 한다. 지금에 와서는 OpenAPI는 RESTful API 디자인에 대한 명세(specification)를 말하고, Swagger는 OpenAPI를 구현하기 위한 툴이라고 한다.

### restdocs-api-spec
[restdocs-api-spec](https://github.com/ePages-de/restdocs-api-spec#gradle)은  스프링 부트에서 OpenAPI 스펙에 맞게 HTTP API 문서를 자동으로 생성해주는 라이브러리다. 이 라이브러리를 사용하면 Spring REST Docs의 결과 파일이 `.adoc`으로 생성되는 게 아니라 OpenAPI 명세(OpenAPI Specification, 이하 OAS)의 형식인 `.yaml` 혹은 `.json`으로 생성되게 된다.

#### Gradle
`build.gradle`에 아래와 같은 라이브러리를 추가하자. 별도의 설정은 필요하지 않다고 한다.

```groovy
plugins {
	// 아래는 생성된 여러 개의 resource.json 파일을 하나의 API 스펙 파일(openapi3.json)로 만드는 데 필요한 플러그인이다.
    id 'com.epages.restdocs-api-spec' version '0.18.2'
}

dependencies {
	// REST Docs를 사용하는 기존 프로젝트에 restdocs-api-spec을 적용하기 위해 MockMvcRestDocumentation에 대한 래퍼를 생성한다.
	testImplementation 'com.epages:restdocs-api-spec-mockmvc:0.18.2'
}

openapi3 {
    server = 'https://localhost:8080'
    title = 'My API'
    description = 'My API description'
    tagDescriptionsPropertiesFile = 'src/docs/tag-descriptions.yaml'
    version = '0.1.0'
    format = 'yaml'
}
```

#### 템플릿 선택
아래와 같은 대안도 있었지만 결국에는 `Swagger-UI`가 무난하게 이쁘고 구성도 간단하며 API 명세 페이지에서 테스트를 해볼 수 있어서 이를 선택했다.

- **Slate:** 이쁘지만 이것저것 설치해야 할 것들이 많다. 팀원들이 로컬에서 문서를 보기 위해서는 로컬에 `Ruby`를 설치하는 등 여간 귀찮은 작업들을 해야 하는데 당연하게 이는 너무 큰 단점이며 이를 감당할 수는 없었다.
- **Redoc:** 물론 이것도 괜찮았지만 `npm`이 설치되어 있어야 하는데, 로컬에서 바로바로 API 문서가 제대로 잘 작성되었는지 확인하고 싶었기도 했고, Asciidoctor를 통해서 좀 더 자유롭게 문서 내용을 커스텀할 수 있었어서 편의성을 버리고 UI를 얻기에는 좀 그럴 것 같다는 생각이 많이 들었다.

#### 사용법
아래와 같이 `ResourceDocumentation`에는 `ResourceSnippet`을 반환하는 resource() 메서드를 사용할 수 있으며, 가장 기본적인 형태로 아래와 같이 `description`을 넘기는 테스트를 작성할 수 있다.

```java
mockMvc
  .perform(post("/carts"))
  .andDo(document("carts-create", resource("Create a cart")));
```

여기서 `ResourceSnippetParameters`를 넘겨서 문서화에 필요한 내용들을 건네줄 수 있다. 이는 아래 코드처럼 `ResourceSnippetParametersBuilder`를 통해 간단하게 만들 수 있다.

```java
mockMvc.perform(get("/carts/{id}", cartId)
  .accept(HAL_JSON))
  .andExpect(status().isOk())
  .andDo(document("cart-get",
    resource(ResourceSnippetParameters.builder()
      .description("Get a cart by id")
      .pathParameters(
        parameterWithName("id").description("the cart id"))
      .responseFields(
        fieldWithPath("total").description("Total amount of the cart."),
        fieldWithPath("products").description("The product line item of the cart."),
        subsectionWithPath("products[]._links.product").description("Link to the product."),
        fieldWithPath("products[].quantity").description("The quantity of the line item."),
        subsectionWithPath("products[].product").description("The product the line item relates to."),
        subsectionWithPath("_links").description("Links section."))
      .links(
        linkWithRel("self").ignored(),
        linkWithRel("order").description("Link to order the cart."))
    .build())));
```

>[!CAUTION]
>`Missing URL template - please use RestDocumentationRequestBuilders with urlTemplate to construct the request`와 같은 오류가 발생할 수 있는데, HTTP 메서드(post, get, patch 등)가 `MockMvcRequestBuilders`의 메서드가 아니라 `RestDocumentationRequestBuilders`의 메서드여야 한다.
>~~~java
>import static org.springframework.restdocs.mockmvc.RestDocumentationRequestBuilders.post;
>~~~