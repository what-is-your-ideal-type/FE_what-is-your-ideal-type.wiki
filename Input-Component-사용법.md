## 📢 개요
- 이 문서는 반복되는 디자인 패턴을 줄이고, 재사용성을 증가시키기 위해 만들어진 해당 프로젝트의 **컴포넌트 모듈**들의 사용법을 설명하기 위한 가이드입니다.
- 팀원들이 간단하게 사용법을 익히고 효율적으로 UI 컴포넌트를 활용하고, 프로젝트 유지보수를 용이하게 하기 위한 목적으로 작성되었습니다.

<br>

## ✉️ `Input` 컴포넌트 사용법

`Input` 컴포넌트는 다양한 스타일과 기능을 갖춘 재사용 가능한 버튼 요소입니다. 이 컴포넌트는 여러 상황에서 다양한 UI 요구사항을 충족시킬 수 있도록 설계되었습니다.

<br>

### ⚙️ 기본 사용법

```jsx
import Inputfrom './components/Input';

function App() {
  return (
    <Input
      type="email"
      placeholder="이메일을 입력해주세요"
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      />
  );
}
```

<br>

### 📝 Props
| Prop     | Type                        | Required | Description                                                   |
|----------|-----------------------------|----------|---------------------------------------------------------------|
| type    | "email"  \| "password";                      | yes| input의 타입                 |
| placeholder    | string                      | yes       | placeholder                                                   |
| value   | string                      | yes      | input의 값                                                 |
| onChange | (event: React.ChangeEvent<HTMLInputElement>) => void| yes      | change이벤트 발생 시 실행할 함수                                                 |




<br>

### 🎨 스타일 적용 예시
```jsx
// email
<Input 
  type="email" 
  placeholder="이메일을 입력해주세요" 
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  />

// password
<Input 
  type="password" 
  placeholder="비밀번호를 입력해주세요" 
  value={password}
  onChange={(e) => setPassword(e.target.value)}
  />
```

<br>

### 🔍 추가 기능

#### 1. 타입별 아이콘 적용
- 타입을 지정하면 해당 타입에 맞는 이미지 아이콘을 적용합니다.