## 📢 개요
- 이 문서는 반복되는 디자인 패턴을 줄이고, 재사용성을 증가시키기 위해 만들어진 해당 프로젝트의 **컴포넌트 모듈**들의 사용법을 설명하기 위한 가이드입니다.
- 팀원들이 간단하게 사용법을 익히고 효율적으로 UI 컴포넌트를 활용하고, 프로젝트 유지보수를 용이하게 하기 위한 목적으로 작성되었습니다.

<br>

### ⚙️ 기본 사용법

```jsx
import Text from './components/Text';

function App() {
  return (
   <Text fontSize="lg" fontWeight="bold" color="black">홈</Text>
}
```

<br>

### 📝 Props
| Prop     | Type                        | Required | Description                                                   |
|----------|-----------------------------|----------|---------------------------------------------------------------|
| fontSize |  "xs" \| "sm" \| "md"(default) \| "lg" \| "xl";                      | no| 폰트 크기                |
| fontWeight| string                      | no| 폰트 굵기|                                           |
| color| string                      | no| 폰트 색상|                                           |



<br>

### 🔍 추가 기능

#### 1. 지정 폰트 크기
지정된 폰트 크기를 사용할 수 있습니다.

| Size | Value |
|------|-------|
| xs   | 8px   |
| sm   | 12px  |
| md   | 18px  |
| lg   | 24px  |
| xl   | 30px  |
