Layered Architecture 구조의 레이어별 테스트 작성법을 알아보았습니다.
레이어별로 1) 어떤 특징이 있고, 2) 어떻게 테스트를 진행하면 좋을지 자신만의 언어로 작성해보자!

# 레이어별 특징
## Presentation Layer
외부 세계와 가장 먼저 만나는 레이어.
외부 세계와 상호작용 하는 레이어.
외부 세계에서 요청을 받아 
Business Layer 와 Persistence Layer 를 통해 요청에 맞는 값을 다시 반환해 준다.

## Business Layer
핵심 비즈니스 로직을 처리하는 레이어.
Presentation Layer 에서 받은 요청을 처리하기 위해
Persistence Layer 에서 데이터를 받아 요청에 맞게 가공해서 Presentation Layer 에 전달해 준다.

## Persistence Layer
외부 데이터와 가장 가까운 레이어.
Business Layer 가 필요한 데이터를 전달해 준다.
