# 까먹지 말라고 적어두는 곳 💭

## 13.4.2 tsconfig - resolveJsonModule
- true로 설정하면 `.json` 파일을 읽을 수 있음
- 이렇게 하면 `.json` 파일을 마치 객체를 내보내는 `.ts` 파일인 것처럼 가져오고 해당 객체의 타입을 `const` 변수인 것처럼 유추

#### 1. 객체가 포함된 JSON 파일 => `구조 분해 가져오기`를 사용할 수 있음

```json
{
  "activist": "Mary Astell"
}
```

```ts
// usesActivist.ts
import { activist } from "./activist.json";

// Logs: "Mary Astell"
console.log(activist);
```

#### array or number 같은 다른 리터럴 타입을 포함한 JSON 파일 => import 구문으로 `*`을 사용함

```json
// activists.json
["Ida B. Wells", "Sojourner Truth", "Tawakkul Karman"]
```

```ts
// useActivists.ts
import * as activists from "./activists.json";

console.log(`${activists.length} activists`);
```
