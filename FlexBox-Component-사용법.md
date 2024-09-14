## 📢 개요
- 이 문서는 반복되는 디자인 패턴을 줄이고, 재사용성을 증가시키기 위해 만들어진 해당 프로젝트의 **컴포넌트 모듈**들의 사용법을 설명하기 위한 가이드입니다.
- 팀원들이 간단하게 사용법을 익히고 효율적으로 UI 컴포넌트를 활용하고, 프로젝트 유지보수를 용이하게 하기 위한 목적으로 작성되었습니다.

<br>

### ⚙️ 기본 사용법

```jsx
import FlexBox from './components/FlexBox';

function App() {
  return (
    <FlexBox direction="column" gap="2px">
      {children}
    </FlexBox>
}
```

<br>

### 📝 Props
| Prop     | Type                        | Required | Description                                                   |
|----------|-----------------------------|----------|---------------------------------------------------------------|
| direction | "row"(default)  \| "column";                      | no| flex 방향 지정                 |
| gap | string                      | no| gap 값 지정|                                           |





<br>

### 🎨 스타일 적용 예시
```jsx
// row
<FlexBox gap="24px">
  {children}
</FlexBox>

// column
<FlexBox direction="column" gap="24px">
  {children}
</FlexBox>
```

<br>

### 🔍 추가 기능

#### 1. 보조 축 정렬
- `align-items: center;`이 지정되어 있습니다.