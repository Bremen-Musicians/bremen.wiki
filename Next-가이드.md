1. NextJS란
    - React를 기반으로 하는 서버 사이드 렌더링과 정적사이트 생성 기능을 제공하는 JS 프레임워크이다.
    - 기본적으로 SSR이므로 CSR을 하기위해 'use client'를 파일 가장 상단에 추가해야 한다.
2. 서버 사이드 렌더링 vs 클라이언트 사이드 렌더링
    - 서버 사이드 렌더링(SSR)
        - 서버에서 페이지 만들어서 클라이언트에게 보내어 화면에 표시하는 기법으로 JS를 처리해서 html로 보내준다.
        - 클라이언트가 JS를 사용할 수 없는 환경에서도 화면 구현이 가능하다.
        - 장점:
            - 첫 페이지 로딩 속도 CSR에 비해 빠르다.
            - SEO 최적화가 가능하다.
        - 단점:
            - 페이지 이동 시 속도가 느리다.(페이지 이동마다 데이터 요청, 서버 응답을 한다.)
    - 클라이언트 사이드 렌더링(CSR)
        - 서버에서 클라이언트에게 데이터를 보내주면 클라이언트(브라우저)가 렌더링을 처리한다.
        - 유저와 상호작용이 필요한 경우 무조건 클라이언트 사이드 렌더링이다.
        - 장점:
            - 서버 트래픽이 적다.
            - 빠른 인터렉션 구현이 가능하다.
        - 단점:
            - 첫 페이지 로딩 속도가 SSR에 비해 느리다(처음 서버와 연결 시 전체 페이지에 대한 데이터를 받는다).
            - SEO(검색엔진최적화)에 대해 추가적인 보완 작업이 필요하다(포털 검색엔진 크롤러가 웹사이트에 대한 데이터 수집을 못 할 수 있다. 검색엔진에 JS엔진이 내장되지 않은 경우 크롤링에 어려움이 있어 별도의 보완작업이 필요하다 - sitemap 문서 작성으로 보완 가능하다).
3. 서버 컴포넌트
    - 서버 컴포넌트 =/= 서버 사이드 렌더링
    - 서버 컴포넌트: 서버에서 렌더링울 실행한다(데이터 보여주기 등 클라이언트와 상호작용 없는 경우에 적용한다.).
    - 장점:
        - 서버에서 실행하므로 데이터 요청 지연을 줄일 수 있다.
        - 서버에서만 동작하므로 보안에 더 자유로워 다양한 종류의 백엔드 리소스에 접근이 가능하다.
        - 초기로드 속도를 향상 시킬 수 있다.
        - JS 번들사이즈를 축소할 수 있다(HTML이 아닌 특별한 형태로 렌더링되어 클라이언트에 전달시, 클라이언트로 전달되는 번들 사이즈를 감소할 수 있다).

        ![image](https://github.com/Bremen-Musicians/bremen/assets/139305118/6f549f8e-706c-4a76-9d4f-36568ba12c41)

        
        ![image](https://github.com/Bremen-Musicians/bremen/assets/139305118/4648d553-103f-4f89-af3a-db4cecdbd8b9)
        
4. 훅
    1. useRouter
        - 클라이언트 훅이다.
        - 페이지를 이동 시키는데 사용된다.
        - 예시 코드
            
            ```jsx
            import { useRouter } from 'next/naviagation'
            import { useEffect } from 'react';
            
                    const Form = () => {
            
                    const router = useRouter();
                        const { zustandProblemNumber } = useProblemNumberStore();
                    const problemNumber = zustandProblemNumber;
            
                    // problemNumber 없을 시 입력페이지로 이동
                    useEffect(() => {
                        if (!problemNumber) {
                        router.push(`/help`);
                        }
                    }, [problemNumber, router]);
            
                    return(
                        <div/>
                    )
                    }
            ```
            
    2. useParams
        - 클라이언트 훅이다.
        - url 페이지 폴더 외부에서 url parameter를 가져올 수 있다.(내부에서는 props.params.XX로 가능하다).
        - 예시 코드
            
            ```jsx
            
            import {useParams} from 'next/navigation';
            
                export function Control(){
                const params = useParams();
                const id = params.id;
            
                return(
                    <Link href = {'/update/${id}'}>Update</Link>
                )
                }
            ```
            
5. 이미지 사용
    - <img> vs <Image>
        - <Imgae>는 NextJS에서 제공하는 이미지 최적화 컴포넌트이다.
            - 이미지 최적화로 인해 검색엔진에 노출되기 유리하다.
        - 브라우저가 페이지 로드하는 동안 이미지를 렌더링 시키지 않고, 사용자가 스크롤해서 이미지가 화면에 표시될 때까지 로딩을 지연시킨다.
            - 페이지 초기 렌더링 성능을 향상시킬 수 있다.
    - <Image> src, width, height, alt 필수로 넣어야 한다.
    ```
    import Image from 'next/image'
 
    export default function Page() {
    return (
        <Image
        src="/profile.png"
        width={500}
        height={500}
        alt="Picture of the author"
        />
        )
    }
    ```
6. 참고자료  
[Next.js 공식문서](https://nextjs.org/docs)  
[요즘 it magazine - 새로 등장한 '리액트 서버 컴포넌트' 이해하기](https://yozm.wishket.com/magazine/detail/2271/)