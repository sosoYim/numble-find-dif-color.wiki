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

- 위의 비교 방법 유지 & Board에 이벤트 위임
  - stage에 따른 pieces 갯수, pieces 갯수에 따른 랜덤 정답 idx를 상태로 빼기
  - stage에 의존하는 useEffect에서 랜덤 색상의 pieces 갯수 만큼의 요소 생성
  - 문제 : stage가 변하지 않으면 Board 자식 요소들이 변하지 않는다.
  - 생각 중인 해결 방안 : Board를 강제 리랜더링 시킨다. (key 이용 혹은 props 전달)

### 공부해야할 개념
- target VS currentTarget

### 현 상태
- 난이도별 색상 차이 조절 제외 기본 기능 구현

### 다음 할 일
- fix: 타이밍에 따라 헤더에 남은 시간이 0으로 업데이트 되지 않는 경우 고치기
- fix: stage가 변하지 않으면 Board 자식 요소들이 변하지 않는 고치기
- feat: Header 컴퍼넌트 분리
- 관심사별 분리
