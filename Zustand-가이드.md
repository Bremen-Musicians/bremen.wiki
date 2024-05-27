## zustand  
- 전역 상태 관리 라이브러리이다.
- vue의 피니아와 비슷하다.
- 많이 넣을 시에 관리하기 어려워질 수 있다.
- store폴더에 넣는다.

### zustand 튜토리얼
1. store폴더에 .ts파일을 만든다.
2. import { create } from 'zustand'; 를 작성한다.
3. 새로고침시 날라가는 것을 방지하기 위해 import { persist } from 'zustand/middleware'; 를 넣는다.
4. 인터페이스를 작성한다
5. const를 작성한다
6. export default를 작성한다.

## 예시코드
    
```tsx
//useHelpRequestStore

import { create } from "zustand";
import { persist } from "zustand/middleware";

/**
 * zustandRefreshStart: number <- 저장할 변수
 * setZustandRefreshStart: (newStart: number) => void; <- 업데이트
 * removeRefreshStart: () => void; <- 삭제(set 사용해서 없애도 괜찮)
 */
interface IHelpRequest {
  zustandRefreshStart: number;
  setZustandRefreshStart: (newStart: number) => void;
  removeRefreshStart: () => void;
}

const useHelpRequestStore = create<IHelpRequest>()(
  persist(
    (set) => ({
      zustandRefreshStart: 0,
      setZustandRefreshStart: (newStart: number) =>
        set({ zustandRefreshStart: newStart }),
      removeRefreshStart: () => ({ zustandRefreshStart: 0 }),
    }),
    {
      name: "helpRequest",
    }
  )
);

export default useHelpRequestStore;
export type { IHelpRequest };
```
    
## Zustand hydration
    
**Zustand+Next.js: SSR시 최초 렌더링 될 때, 초기값 출현!!**

### 보통 발생하는 에러 원인
- 서버에서 렌더링된 HTML과 text content가 불일치한다.
- 초기 UI와 서버에서 렌더링 된 UI와 불일치한다.
- 에러가 Suspense boundary 밖에서 발생시, 전체 루트가 클라이언트 렌더링으로 교체된다.
### 대안
- 커스텀 훅을 이용하여 주스탠드가 좀 늦게 나오도록 한다.

**<커스텀훅>**

```tsx
// useStore.ts(커스텀훅)
import { useState, useEffect } from 'react'

const useStore = <T, F>(
  store: (callback: (state: T) => unknown) => unknown,
  callback: (state: T) => F,
) => {
  const result = store(callback) as F
  const [data, setData] = useState<F>()

  useEffect(() => {
    setData(result)
  }, [result])

  return data
}

export default useStore
```

**<스토어>** - 일반적인 스토어

```tsx
// useBearStore.ts

import { create } from 'zustand'
import { persist } from 'zustand/middleware'

// the store itself does not need any change
export const useBearStore = create(
  persist(
    (set, get) => ({
      bears: 0,
      addABear: () => set({ bears: get().bears + 1 }),
    }),
    {
      name: 'food-storage',
    },
  ),
)
```

**<페이지 삽입>**
```
// yourComponent.tsx

import useStore from './useStore'
import { useBearStore } from './stores/useBearStore'

const bears = useStore(useBearStore, (state) => state.bears)
```

## 참고자료
[zustand 공식문서](https://docs.pmnd.rs/zustand/integrations/persisting-store-data#usage-in-next.js)  
[zustand + next.js written by conrad.log 블로그](https://velog.io/@yhg0337/zustand-Nextjs-%EC%8B%9C%EC%9E%91%EA%B3%84%EA%B8%B0)