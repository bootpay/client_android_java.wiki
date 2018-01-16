결제 요청시에 고객에게 대금이 청구되는 방법을 설정하는 영역입니다. **해당 함수를 사용하지 않을 경우 결제수단을 선택하는 화면으로 이동합니다.**

## 사용
```java
.setMethod(Method value)
```
```java
.setMethod(String value)
```

## 파라미터
### Method
* `Method.CARD` : 신용카드 ISP 결제(인증)
* `Method.CARD_SIMPLE` : 신용카드 수기 결제(비인증)
* `Method.BANK` : 계좌이체
* `Method.VBANK` : 가상계좌
* `Method.PHONE` : 휴대폰 소액결제
* `Method.SELECT` : 결제수단 선택 페이지 호출

### String
* `"card"` : 신용카드 ISP 결제(인증)
* `"card_simple"` : 신용카드 수기 결제(비인증)
* `"bank"` : 계좌이체
* `"vbank"` : 가상계좌
* `"phone"` : 휴대폰 소액결제
* `""` : 결제수단 선택 페이지 호출

# PG별 지원 결제수단

## 다날
### PC
* `card`
* `vbank`
* `phone`
### Mobile
* `card`
* `vbank`
* `phone`

## KCP
### PC
* `card`
* `bank`
* `vbank`
* `phone`
### Mobile
* `card`
* `phone`

## 이니시스
### PC
* `card`
* `bank`
* `vbank`
* `phone`
### Mobile
* `card`
* `bank`
* `vbank`
* `phone`

## LG U+
### PC
* `지원예정`
### Mobile
* `지원예정`