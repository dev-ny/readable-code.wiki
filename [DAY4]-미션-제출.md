# DAY4 미션
1. 아래 코드와 설명을 보고, [섹션 3. 논리, 사고의 흐름]에서 이야기하는 내용을 중심으로 읽기 좋은 코드로 리팩토링해 봅시다.
2. SOLID에 대하여 자기만의 언어로 정리해 봅시다.

## 리팩토링
### 원본코드
* 사용자가 생성한 '주문'이 유효한지를 검증하는 메서드. 
* Order는 주문 객체이고, 필요하다면 Order에 추가적인 메서드를 만들어도 된다. (Order 내부의 구현을 구체적으로 할 필요는 없다.) 
* 필요하다면 메서드를 추출할 수 있다.
```java
public boolean validateOrder(Order order) {
    if (order.getItems().size() == 0) {
        log.info("주문 항목이 없습니다.");
        return false;
    } else {
        if (order.getTotalPrice() > 0) {
            if (!order.hasCustomerInfo()) {
                log.info("사용자 정보가 없습니다.");
                return false;
            } else {
                return true;
            }
        } else if (!(order.getTotalPrice() > 0)) {
            log.info("올바르지 않은 총 가격입니다.");
            return false;
        }
    }
    return true;
}
```
### 리팩토링 코드
```java
public boolean validateOrder(Order order) {
    if (order.hasNoItems()) {
        log.info("주문 항목이 없습니다.");
        return false;
    } 
    
    if (order.isValidTotalPrice()) {
        if (order.hasCustomerInfo()) {
            return true;
        }

        log.info("사용자 정보가 없습니다.");
        return false;
    }

    if (order.isNotValidTotalPrice()) {
        if (order.hasCustomerInfo()) {
            return true;        
        }   

        log.info("올바르지 않은 총 가격입니다.");
        return false;
    }
    
    return true;
}
```
## SOLID
- SRP (Single Responsibility Principle): 단일 책임 원칙
- OCP (Open-Closed Principle): 개방 폐쇄 원칙
- LSP (Liskov Substitution Principle): 리스코브 치환 원칙
- ISP (Interface Segregation Principle): 인터페이스 분리 원칙
- DIP (Dependency Inversion Principle): 의존성 역전 원칙


