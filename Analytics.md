사용자의 페이지 전환을 추적하기 위한 기능으로, 사용자 분석 정보를 더욱 자세히 확인해보고 싶은 경우 사용하시면 됩니다. **이 부분은 반드시 구현할 필요는 없으며, 부트페이가 제공하는 더 다양한 기능들을 사용하기 원한다면 화면 전환시 호출하면 됩니다.**

## 최초 실행(필수)
데이터 전송과 내부 DB의 접근을 위한 초기화 과정이 필요하기 때문에 Analytics 사용을 위해서는 반드시 처음으로 호출되어야 하는 함수입니다.
```java
BootpayAnalytics.init(Context context, String applicationId)
```
* **Analytics를 사용하려면 반드시 `init`함수를 먼저 호출해야 합니다.**
* 설계상으로는 Application을 상속한 클래스에서 호출하는 것이 좋으나, Activity에서 호출해도 무관합니다.
* ApplicationID는 [부트페이 관리자 페이지](https://admin.bootpay.co.kr/login)에서 확인할 수 있습니다.

## 로그인(선택)
사용자의 로그인 정보를 수집하기 위한 함수입니다. 수집할 정보만 선택해서 값을 전달하면 됩니다.
```java
BootpayAnalytics.login(String id)
```
```java
BootpayAnalytics.login(
    String id,
    String email,
    String userName,
    String gender,
    String birth,
    String phone,
    String area)
```

## 페이지 전환(선택)
사용자의 페이지 전환 동선 추적을 위한 함수입니다. 수집할 정보만 선택해서 값을 전달하면 됩니다.
```java
BootpayAnalytics.start(
    String url,
    String page_type,
    String imageUrl,
    String itemUnique,
    String itemName)
```