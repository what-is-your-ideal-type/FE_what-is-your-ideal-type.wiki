## 📢 개요
- 이 문서는 반복되는 디자인 패턴을 줄이고, 재사용성을 증가시키기 위해 만들어진 해당 프로젝트의 **컴포넌트 모듈**들의 사용법을 설명하기 위한 가이드입니다.
- 팀원들이 간단하게 사용법을 익히고 효율적으로 UI 컴포넌트를 활용하고, 프로젝트 유지보수를 용이하게 하기 위한 목적으로 작성되었습니다.

<br>

## 🖱️ `Button` 컴포넌트 사용법

`Button` 컴포넌트는 다양한 스타일과 기능을 갖춘 재사용 가능한 버튼 요소입니다. 이 컴포넌트는 여러 상황에서 다양한 UI 요구사항을 충족시킬 수 있도록 설계되었습니다.

<br>

### ⚙️ 기본 사용법

```jsx
import Button from './components/Button';

function App() {
  return (
    <Button onClick={() => alert('Button clicked!')}>Click Me!</Button>
  );
}
```

<br>

### 📝 Props
| Prop     | Type                        | Required | Description                                                   |
|----------|-----------------------------|----------|---------------------------------------------------------------|
| label    | string                      | no       | 버튼에 표시될 텍스트                 |
| width    | string                      | no       | 버튼의 너비                                                   |
| height   | string                      | no       | 버튼의 높이                                                   |
| bgColor  | "main" \| "sub" \| "transparent"   | no       | 버튼의 배경 색상 (default: "main")                           |
| children | React.ReactNode             | no       | 버튼의 자식 요소 (텍스트 외에 다른 요소를 포함할 수 있음)     |
| style    | React.CSSProperties         | no       | 버튼의 추가 스타일                                           |
| onClick  | () => void                   | yes      | 버튼 클릭 시 호출되는 함수                                  |
| style| React.CSSProperties | no      | 커스텀 스타일 요소                                  |



<br>

### 🎨 스타일 적용 예시
```jsx
// 기본 사용법
<Button onClick={() => alert('Button clicked!')}>Click Me!</Button>

// string 외 타입 사용법
<Button label="test-image" onClick={() => alert('Button clicked!')}>
  <img src="test.jpg" alt="test" />
</Button>


// 
<Button 
  width="50px" 
  height="50px"
  bgColor="sub"
  onClick={() => alert('Button clicked!')}
>Sub Button</Button>
```

<br>

### 🔧 커스터마이징
`style` props를 사용하여 사용자 정의 스타일을 쉽게 적용할 수 있습니다. `style` props가 많이 사용된다면 해당 스타일을 모듈화 진행하겠습니다.

아래 예시는 추가적인 스타일링을 적용하는 방법입니다.

```jsx
<Button style={{
  width: "50px",
  height: "50px",
  position: "absolute",
  backgroundColor: "red",
  // 다른 스타일 속성들...
}}>
  Custom Button
</Button>
```

<br>

### 🔍 추가 기능

#### 1. 웹 접근성
- `role` 속성이 `button`으로 명시되어 있습니다.
- `children`의 타입이 `string`일 경우, `aria-label` 속성이 자동으로 해당 문자열로 설정됩니다.
- `children`의 타입이 `string`이 아닐 경우, `label` prop을 사용하여 `aria-label`을 직접 설정할 수 있습니다.

#### 2. Safari 브라우저 active 이벤트 버그 수정
- Safari 브라우저에서 터치 이후 버튼이 계속해서 `active` 상태로 유지되는 버그를 수정했습니다. `bgColor` prop에 따라 배경색이 `background-color`와 동일하게 변경되도록 하였으며, `bgColor`가 제공되지 않은 경우 기본값으로 `"main"` 색상을 사용합니다.
  
 ```css
  &:active {
    background-color: ${({ bgColor }) => 
      bgColor ? ColorMap[bgColor].background : ColorMap['main'].background
    };
  }
```

#### 3. `children`의 타입
- `children`의 타입이 `string`이 아닐 경우, `padding` 값이 `0`으로 초기화되어 `children` 요소와 정확히 맞게 됩니다.

<br>

### 🔑 기술적 의사결정

#### 1. 왜 bgColor를 사용하나요?
`bgColor` prop은 버튼의 배경색을 쉽게 변경할 수 있도록 하기 위해 도입되었습니다. 

`bgColor`를 입력하면, `ColorMap`을 참조하여 해당 색상에 맞는 `background`와 `hover` 색상이 자동으로 적용됩니다. 이 방식은 디자인 일관성을 유지하면서도 다양한 색상 조합을 쉽게 사용할 수 있게 합니다. 
```ts
// colorMap.ts
export const ColorMap: {
  [key: string]: { background: string; hover: string };
} = {
  main: {
    background: "#706EF4",
    hover: "#5b5dd7",
  },
  sub: {
    background: "#D1D5DB",
    hover: "#b1b5c1",
  },
  white: {
    background: "white",
    hover: "#f0f0f0",
  },
};

```

#### 2. 왜 children을 타입별로 출력값을 다르게 했나요?
프로젝트의 요구 사항 중 하나는 버튼이 다양한 형태의 `children`을 수용해야 한다는 것이었습니다. 특히, 이미지와 같은 비텍스트 콘텐츠를 버튼 내부에 배치할 필요가 있었습니다. 

이를 위해 별도의 버튼 컴포넌트를 만들기보다는 하나의 컴포넌트가 다양한 타입의 `children`을 처리할 수 있도록 설계했습니다. 이렇게 함으로써 코드의 재사용성을 높이고, 팀원들이 복잡한 컴포넌트 구조를 이해하기 쉬워지며, 개발 효율성을 향상시킬 수 있습니다.

#### 3. 커스텀은 왜 style props를 사용하나요?
`style props`를 사용함으로써 버튼 컴포넌트에 대한 커스텀 스타일링을 유연하게 적용할 수 있습니다. 프로젝트 개발 과정 중 급작스럽게 스타일 조정이 필요할 수 있기 때문에, `style props`를 열어두었습니다. 

그러나 기본적으로는 스타일링을 `style props`를 통해 직접 적용하는 것을 지양하며, 필요할 경우 스타일 모듈화 작업을 통해 코드의 일관성과 유지보수성을 개선할 계획입니다.