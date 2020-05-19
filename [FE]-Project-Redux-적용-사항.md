# 사용하는 기술
---
### react-actions
```
yarn add react-actions
```
>
- createAction : action 생성 함수를 좀 더 간결하게 구현할 수 있다.

```
// 기존 action 함수 생성 방법

export const increaseCounter = () => {
  return {
    type: "INCREASE",
  };
};

export const decreseCounter = () => {
  return {
    type: "DECREASE",
  };
};

// createAction을 사용한 action 함수 생성 방법

export const increaseCounter = createAction(INCREASE);
export const decreseCounter = createAction(DECREASE);

// event value 등을 받을 때

export const inputHandler = createAction(INPUT, (input) => input);

```

handleActions : reducer switch문 또는 if else문이 아닌 handleActions 라는 함수로 각 액션의 업데이트를 관리할 수 있다.
```
//기존 reducer 함수

const counter = (state = initialValue, action) => {
  switch (action.type) {
    case INCREASE:
      return {
        ...state,
        number: state.number + 1,
      };
    case DECREASE:
      return {
        ...state,
        number: state.number - 1,
      };
  }
};

// handleActions를 사용한 reducer 함수 생성방법

export const counter = handleActions(
  {
    ["INCREASE"]: (state) => ({ ...state, number: state.number + 1 }),
    ["DECREASE"]: (state) => ({ ...state, number: state.number - 1 }),
 },
  initialValue
);

// action으로 type 이 외의 값을 받을 때

 ["INPUT"]: (state, { payload: input }) => ({
      ...state,
      title: input,
    }),


```

### combinReducers
```
yarn add redux
```
- combinReducers : 여러 reducer들을 하나의 store로 합해줄 때 사용한다.