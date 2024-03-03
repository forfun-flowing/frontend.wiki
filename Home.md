# 브랜치 전략
`main` → `dev` → `feat` / `fix`

#### 네이밍 컨벤션
- 타입/이슈번호-세부내용
- ex) `feat/23-button`

# 코딩 컨벤션
### 모듈
- tsconfig.json에 정의되어 있는 절대경로 alias를 활용합니다.
- e.g. `import Button from '@/component/...'`
- `"@/*": ["./*"]`

### 컴포넌트 관리
- 특정 도메인에서만 사용되는 경우(서버 컴포넌트, 클라이언트 컴포넌트)는 `app/(페이지)/components` 폴더에서 관리합니다.
- 공통적으로 사용되는 컴포넌트의 경우 `src/components`에서 관리해주세요.

### 변수명
- 기본적으로 camelCase를 따릅니다.
- 불린형: `is` + 조건
- 타입 이름은 기본적으로 ~ Type 으로 합니다. 그리고 선언 병합을 방지하기 위해 type 으로 정의합니다.
- API : `~Response` , `~Request`

```ts
export type CommonResponse = {   message?: string;   status?: number;   code?: string; }

type ToDoResponse = CommonResponse & {
data: T;
}
```

### 컴포넌트 함수 네이밍
- 함수 선언식 export default function

### 이벤트 핸들러
- `handle~`로 통일합니다.
props로 내려주게 될 경우 `handleOn<Event>` 로 통일합니다.
type을 import 하게 되는 경우 `import type` 형태로 가져와주세요