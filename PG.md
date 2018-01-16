Payment Gateway의 약자로, 인터넷 상에서 금융 기관(은행)과 하는 거래를 대행해 주는 서비스를 말합니다.
**PG를 설정하지 않을 경우 PG를 선택하는 화면으로 전환됩니다.**

## 사용
```java
.setPg(PG value)
```
```java
.setPg(String value)
```

## 파라미터(선택 가능)
### enum
* `PG.BOOTPAY` `지원예정`
* `PG.PAYAPP` `지원예정`
* `PG.DANAL`
* `PG.KCP`
* `PG.INICIS`

### String
* `"bootpay"` `지원예정`
* `"payapp"` `지원예정`
* `"danal"`
* `"kcp"`
* `"inicis"`


***

KCP를 샌드박스 모드로 결제 테스트를 진행하는 경우에 실제 거래는 발생하지 않습니다.
결제 완료 데이터만 onConfirm(String s)에서 호출됩니다.