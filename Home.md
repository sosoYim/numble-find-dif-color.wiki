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

## Day3(2022-02-05)
- fix: stage가 변하지 않으면 Board 자식 요소들이 변하지 않는 고치기
- refactor: 정답 판별시 dataset을 사용하지 않도록 변경 : target과 targetCurrent.children 으로 비교
- feat: Header 컴퍼넌트 분리
- feat: stage에 따라 Piece 컴퍼넌트 크기 변경
- 난이도별 색상 차이 조절

### 고민
- score에 의존하여 보드 재랜더링 중이다. score가 변하지 않은채 게임이 끝난 상태에서
  - isGaming 상태를 두어 Board 컴퍼넌트를 재랜더링 시키느냐
  - Board 컴퍼넌트를 강제 재랜더링 시키느냐

### 공부해야할 개념
- dispatch 작동 흐름 (async await)
- margin 병합과 flex / margin 해석 차이에 따른 파이어폭스 크로스브라우징 이슈 / grid
- useMemo 의 메모리 절감 효과 (Q. Board 컴퍼넌트에 useMemo를 씌우는 것이 좋은 선택인가)

### 현 상태
- 기본 기능 구현

### 다음 할 일
- fix: 타이밍에 따라 헤더에 남은 시간이 0으로 업데이트 되지 않는 경우 고치기
- 관심사별 분리

## Day4~8(2022-02-06 ~ 2022-02-10)
- State Reducer Pattern 으로 리팩토링

### 고민
- 상태관리를 어떻게 할지...
  - 하나의 게임판이라고 볼 수 있는 Board 컴퍼넌트를 어떻게 사용할지 고민할 필요없이 사용하게 하고 싶었다. (제어의 역전) 즉, 필수적으로 필요한 stage와 isGaming에 대한 정보만 있으면 복잡한 상태관리를 신경쓰지 않고 컴퍼넌트를 사용할 수 있게하려 하였다. 단, 원하는 경우엔 수정도 가능하게 하고싶었다.
- 디렉토리 구조를 어떻게 할지...
  - 컴퍼넌트에 기본값으로 종속되는 reducer들을 컴퍼넌트 폴더 내부에 있는 것이 적합하다고 생각하였다.
  - 반면 hooks은 하나의 폴더로 분리하여 모았다.
  - 전반적인 게임에 관한 상태는 gameReducer라 칭하고, 가장 상단 컴퍼넌트인 App 컴퍼넌트 안에 넣었다. 하지만 appReducer가 아닌 것이 마음에 걸린다(?)

### 현 상태
- State Reducer Pattern 구조로 리팩토링

### 다음 할 일
- fix: 타이밍에 따라 헤더에 남은 시간이 0으로 업데이트 되지 않는 경우 고치기
- 상수 분리
