Welcome to the numble-find-dif-color wiki!

## Day1(2022-02-04)
- CRA, typescript, ESLint, Prettier 로 초기 환경 세팅
- 정적인 마크업과 스타일

## Day2(2022-02-04)
- 기본 기능 구현

### 고민
- 기본 구조
  - App -> Header, Board(->Piece)

- Board에 이벤트 위임을 하면서 target요소가 정답인지 알기 위해 data-idx를 두는 것이 맞을까? 
  - Piece에 각각 이벤트를 걸거나
  - data-idx로 비교하는 것 말고 다른 방법을 생각해보자(타겟의 배경 색 스타일을 비교하는..?)

### 공부해야할 개념
- target VS currentTarget
