# Vanilla Redux

Redux를 익히기 위한 학습용 저장소입니다. Create React App 셸 위에서 DOM 버튼과 Redux 스토어만으로 동작하는 카운터 예제를 담고 있습니다.

## 내용

- `src/index.js`: `createStore`로 카운터 리듀서(`countModifier`) 등록, `subscribe`로 화면 갱신, `dispatch({ type: "ADD" | "MINUS" })`로 상태 변경
- `public/index.html`: `#add`, `#minus` 버튼과 현재 값을 표시하는 `<span>` (CRA 템플릿의 `<div id="root">` 대신 버튼을 직접 둠)
- `react-redux`는 아직 사용하지 않고 Vanilla Redux만 구현돼 있습니다.

## 실행

```bash
yarn install
yarn start
```

`package.json` 스크립트: `start`, `build`, `test`, `eject` (react-scripts 4.0.2, React 17, redux 4.0.5)
