## 정의
고객의 결제 요청시에 대금이 청구되는 수단입니다.

## 사용
```java
.setMethod(Method value)
```
```java
.setMethod(String value)
```

## 파라미터
### Method
* `Method.CARD`
* `Method.CARD_SIMPLE`
* `Method.BANK`
* `Method.VBANK`
* `Method.PHONE`
* `Method.SELECT`

### String
* `"card"`
* `"card_simple"`
* `"bank"`
* `"vbank"`
* `"phone"`
* `""`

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