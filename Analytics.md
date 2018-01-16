사용자의 페이지 전환을 추적하기 위한 기능으로, 분석 정보를 자세히 확인해보고 싶은 경우 사용하시면 됩니다. **이 부분은 반드시 구현할 필요는 없으며, 부트페이가 제공하는 더 다양한 기능들을 사용하기 원한다면 화면 전환 영역에서 구현할 수 있습니다.**

## 사용

### 최초 실행시
```java
BootpayAnalytics.init(Context context, String applicationId)
```
Application을 상속한 클래스에서 호출하는 것으로 설계되었지만, Activity에서 실행해도 무관합니다.