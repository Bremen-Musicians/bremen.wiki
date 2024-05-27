## 예시코드
 **axios**

```
/**
 * 1. 인스턴스(instance.tsx)를 만들어 놓은 후, 임포트하여 사용한다.
 */

import { instance } from "@/api/instance";

/**get -1번 */
instance
  .get<HistoryList[]>(`/chat/history/list/${Number(problemNumber)}`)
  .then(({ data }: { data: HistoryList[] }) => setProblemHistoryList(data))
  // eslint-disable-next-line no-console
  .catch((Error) => console.log(Error));

/**get-2번 */
const fetchProblemCrawl = async ({ problemId }: FetchProblemCrawlRequest) => {
  const res = await instance.get<FetchProblemCrawlResponse>(
`/problem/crawl/${problemId}`
);
  return res;
};

/**post-1번
 * 데이터 저장이 필요할경우 .then()에 useState에 이용한다.
 */
instance
  .post<FetchRegistHelpRequest>("/help/waitqueue", data)
  // eslint-disable-next-line no-console
  .catch((Err) => console.error(Err));

/**post-2번 */
const fetchPostCompiler = async (data: FetchPostCompilerRequest) => {
  const res = await instance.post<FetchPostCompilerResponse>(`/compiler`, data);
  return res;
};

/**post-3번 */
const res = await instance.post<FetchSendHelpResponse>(`/help/send`, data);

/** delete */
instance
  .delete<Sender>("/help/waitqueue", { data })
  // eslint-disable-next-line no-console
  .catch((Error) => console.error(Error));

```
     
**Hook**
        
- useState & useEffect
            
```tsx
/**
 * 1. useState
 * - const 내용 교체에 사용한다.(set~으로 값을 설정 시, 첫번째 인자가 바뀐다.)
 * - 내용이 바뀔 시 재렌더링이 일어난다.
 *
 * 2. useEffect
 * - 최초 렌더링 시 내부 콜백함수가 실행된다.
 * - 2번째 매개변수([]내부 변수)가 변하면 실행과 재렌더링이 일어난다.
 * - 너무 많은 렌더링을 막기 위해 사용된다.
 */

import { useEffect, useState } from "react";
/**1. useState */
const [sender, setSender] = useState("");
setSender("sender");

/**useEffect */
useEffect(() => {
  //콜백함수
  instance
    .get<ChatRoomInfo>(`/chat/room/${roomId}`)
    .then(({ data }: { data: ChatRoomInfo }) => {
      setSender(data.sender);
    })
    // eslint-disable-next-line no-console
    .catch((Error) => console.error(Error));
}, [roomId]);
```

- 상태끌어올리기(State Lifting)
    - 목적: 부모 컴포넌트에서 자식 컴포넌트의 정보를 가져오고 싶다.
    - 방법
        1. 부모 컴포넌트에서 정보를 가져와서 관리할 변수를 useState를 이용해 만든다.
        2. 자식컴포넌트의 값으로 변수를 변환시킬 함수를 만든다.
        3. Props로 자식 컴포넌트에 함수를 전달한다.
        4. 자식 컴포넌트에서 props로 받은 함수에 값을 전달한다.(값 끌어올리기)
            
            <부모컴포넌트>
            
            ```
        
            **import {useState} from 'react';
            import Child from './Child'
                
            const Parent = () => {
            	
            	//1번
                	const [infoFromChild, setInfoFromChild]useState('');
                		
            	//2번
            		const updateInfoAtChild = (liftedInfo) => {
            			setInfoFromChild(liftedInfo);
            		};
                		
            		console.log(infoFromChild);
                		
            		return(
                	//3번
                		<Child functionForLiftInfo = {updateInfoAtChild}/>
            			);
            	};
                
                export default Parent;**
            ```
                
            <자식컴포넌트>

            ```
            const Child = ({functionForLiftInfo}) => {

            //5번
            const handleClick = (event) => {
            functionForLiftInfo(event.target.textContent);
            }

            return(
                <div>
                    <button onClick = {handleClick}>버튼을</button>
                    <button onClick = {handleClick}>누르면</button>
                    <button onClick = {handleClick}>버튼의</button>
                    <button onClick = {handleClick}>정보가</button>
                    <button onClick = {handleClick}>부모로</button>
                    <button onClick = {handleClick}>올라가는</button>
                    <button onClick = {handleClick}>상태끌어올리기</button>
                </div>
                );
            };
            export default Child;
            ```
## 참고자료
[React 공식문서](https://ko.legacy.reactjs.org/docs/hooks-intro.html)