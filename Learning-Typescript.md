# 💭 까먹지 말라고 적어두는 곳

## 13.4.2 tsconfig - resolveJsonModule
- true로 설정하면 `.json` 파일을 읽을 수 있음
- 이렇게 하면 `.json` 파일을 마치 객체를 내보내는 `.ts` 파일인 것처럼 가져오고 해당 객체의 타입을 `const` 변수인 것처럼 유추

1. 객체가 포함된 JSON 파일 => `구조 분해 가져오기`를 사용할 수 있음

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

2. array or number 같은 다른 리터럴 타입을 포함한 JSON 파일 => import 구문으로 `*`을 사용함

```json
["Ida B. Wells", "Sojourner Truth", "Tawakkul Karman"]
```

```ts
// useActivists.ts
import * as activists from "./activists.json";

console.log(`${activists.length} activists`);
```

## 13.5.2 tsconfing - target
- target을 적어도 "es2019" 이상으로 지정하지 않을 이유가 없음
  - 2022년 전 세계 사용자의 0.1% 이상을 서비스하는 브라우저의 모든 배포 버전이 최소한 ECMA 스크립트 2019 ~ 2021을 지원하기 때문.
  - LTS 지원 버전의 Node.js도 ECMA스크립트 2021을 지원함

## 15.1.1 type operations - 매핑된 타입
- 각 멤버에 전부 | null 을 추가하는 법
```ts
  interface BirdVariants {
    dove: string;
    eagle: boolean;
  }

  type NullableBirdVariants = {
    [K in keyof BirdVariants]: BirdVariants[K] | null;
  };

  //   다음과 같음:
  //   {
  //     dove: string | null;
  //     eagle: boolean | null;
  //   }
}
```
- 유틸리티 타입 확인해보기 (https://www.typescriptlang.org/docs/handbook/utility-types.html)

## 15.3 never
1. 교차, 유니언 타입
```ts
type NeverIntersection = never & string; // type: never
type NeverUnion = never | string; // type: string
```
2. 조건부 타입
```ts
type OnlyStrings<T> = T extends string ? T : never;

type RedOrBlue = OnlyStrings<"red" | "blue" | 0 | false>; // "red" | "blue" 가 됨
```
3. 매핑된 타입
```ts
type OnlyStringProperties<T> = {
  [K in keyof T]: T[K] extends string ? K : never;
}[keyof T];
//   [keyof T]로 해당 타입의 멤버를 요청 -> 모든 매핑된 타입의 결과 유니언이 생성 => never는 필터링

interface AllEventData {
  participants: string[];
  location: string;
  name: string;
  year: number;
}

type OnlyStringEventData = OnlyStringProperties<AllEventData>; // "location" | "name"
```