## 📢 개요
- 이 문서는 반복되는 디자인 패턴을 줄이고, 재사용성을 증가시키기 위해 만들어진 해당 프로젝트의 **컴포넌트 모듈**들의 사용법을 설명하기 위한 가이드입니다.
- 팀원들이 간단하게 사용법을 익히고 효율적으로 UI 컴포넌트를 활용하고, 프로젝트 유지보수를 용이하게 하기 위한 목적으로 작성되었습니다.

<br>

### ⚙️ 기본 사용법

```jsx
import Picture from './components/Picture';

function App() {
  return (
     <Picture imageUrl={imageUrl} altText="이상형 이미지" />
}
```

<br>

### 📝 Props
| Prop     | Type                        | Required | Description                                                   |
|----------|-----------------------------|----------|---------------------------------------------------------------|
| imageUrl | string                      | yes| 이미지 소스 경로                |
| altText | string                      | yes|이미지 대체 텍스트|                                           |



<br>

### 🔍 세부 기능

#### 1. 반응형 구현
반응형이 구현되어 있어 따로 지정이 필요 없습니다.

구현 코드는 아래와 같습니다.
```jsx
const Picture = ({ imageUrl, altText }: PictureProps) => {
  return (
    <picture>
      <source
        srcSet={`${imageUrl}.webp 320w,
                  ${imageUrl}.webp 480w,
                  ${imageUrl}.webp 800w,
                  ${imageUrl}.webp 1024w`}
        sizes="(max-width: 320px) 280px, 
                (max-width: 480px) 440px, 
                (max-width: 600px) 500px, 
                (max-width: 800px) 760px, 
                1024px"
        type="image/webp"
      />
      <Image src={`${imageUrl}.jpg`} alt={altText} loading="lazy" />
    </picture>
  );
};
```

#### 2. 지연 로딩
`loading="lazy"` 속성을 사용해 접근성을 높혔습니다.