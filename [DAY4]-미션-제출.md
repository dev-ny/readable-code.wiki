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
    if (order.hasEmptyItems()) {
	Log.ofEmptyItem();
	return false;
    }
	
    if (order.isInValidateTotalPrice()) {
	Log.ofInValidateTotalPrice();
	return false;
    }
	
    if (order.hasNotCustomerInfo())) {
	Log.ofhasNotCustomerInfo();
        return false;
    }
	
    return true;
}


public class Log() {
    private void showInfoLog(String logMessage) {
	log.info(logMessage);
    }
	
    public void ofEmptyItem() {
       showInfoLog("주문 항목이 없습니다.");
    }

    public void ofEmptyCustomerInfo(){
  	showInfoLog("사용자 정보가 없습니다.");
    }

    public void ofInValidatePrice() {
	showInfoLog("올바르지 않은 총 가격입니다.");
    }	
}
```
## SOLID
### SRP (Single Responsibility Principle)
- 단일 책임 원칙
- 하나의 클래스에 하나의 책임만을 갖고있어야 한다
- 높은 응집도와 낮은 결합도를 가져야 한다.
### OCP (Open-Closed Principle)
- 개방-폐쇄 원칙
- 확장에는 개방되어있고 수정에는 닫혀있다.
- 요구사항에 대해서 많은 수정을 해야한다면 그것은 OCP 원칙을 잘 지키지 못한 코드이다.
### LSP (Liskov Substitution Principle)
- 리스코프 치환 원칙
- 부모 대신 자식 클래스가 들어가도 정상적으로 기능 작동이 되어야 한다.
- 자식 클래스에서 부모클래스에서 상속받은 것을 예외를 던지거나 다른 기능으로 만들면 안된다.
### ISP (Interface Segregation Principle)
- 인터페이스 분리 원칙
- 하나의 인터페이스에서는 하나의 기능만 하도록 한다. 
- 사용하지 않는 인터페이스에 의존하면 안된다!
### DIP (Dependency Inversion Principle)
- 의존성 역전 원칙
- 고수준 모듈과 저수준 모듈 모두 추상화에 의존해야 한다!!
