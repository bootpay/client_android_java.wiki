특정한 모델이나 JSON 형태의 `String`을 입력하면 `onDone(String s)`에서 입력한 그대로 JSON 포맷의 `String`을 반환합니다.
웹페이지에서 정보를 저장하고 있을 수 없기 때문에 활용하는 방식입니다.
**안드로이드 모듈 사용자는 해당 함수를 사용하지 않아도 결제가 가능합니다.**

## 사용
```java
.setMethod(Object value)
```
```java
.setMethod(String value)
```
```java
.setMethod(JSONObject value)
```

## 파라미터
* `Object`:
Primitive type으로 이루어진 모델을 사용하면 자동으로 JSON 포멧으로 변환됩니다.

* `String`:
직접 JSON 포멧에 맞게 String을 사용할 수 있습니다. 올바른 JSON 포멧이 아닐경우 에러가 발생할 수 있습니다.

* `JSONObject`:
기본 Java 클래스 중 하나인 JSONObject를 생성해 사용하는 것도 가능합니다.

## 호출 시기
* `onDone(Stirng s)`에서 JSON 형태의 String으로 주어집니다.