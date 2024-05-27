1. NextJS란
    - React를 기반으로 하는 서버 사이드 렌더링과 정적사이트 생성 기능을 제공하는 JS 프레임워크
    - 기본적으로 SSR이므로 CSR을 하기위해 'use client' 파일 가장 상단에 추가해야 함
2. 서버 사이드 렌더링 vs 클라이언트 사이드 렌더링
    - 서버 사이드 렌더링(SSR)
        - 서버에서 페이지 만들어서 클라이언트에게 보내어 화면에 표시하는 기법, JS다 처리해서 html로 보내줌.
        - 클라이언트가 JS를 사용할 수 없는 환경에서도 화면 구현 가능
        - 장점:
            - 첫 페이지 로딩 속도 CSR에 비해 빠름
            - SEO 최적화 가능
        - 단점:
            - 페이지 이동 시 속도 느림(페이지 이동마다 데이터 요청, 서버 응답)
    - 클라이언트 사이드 렌더링(CSR)
        - 서버에서 클라이언트에게 데이터를 보내주면 클라이언트(브라우저)가 렌더링을 처리.
        - 유저와 상호작용이 필요한 경우 무조건 클라이언트 사이드 렌더링
        - 장점:
            - 서버 트래픽 감소
            - 빠른 인터렉션 구현 가능
        - 단점:
            - 첫 페이지 로딩 속도 SSR에 비해 느림(처음 서버와 연결 시 전체 페이지에 대한 데이터를 받음)
            - SEO(검색엔진최적화)에 대해 추가적인 보완 작업 필요(포털 검색엔진 크롤러가 웹사이트에 대한 데이터 수집 못할 수 있음. 검색엔진에 JS엔진 내장 안 된경우 크롤링에 어려움이 있어 별도의 보완작업이 필요 - sitemap 문서 작성)
3. 서버 컴포넌트
    - 서버 컴포넌트 =/= 서버 사이드 렌더링
    - 서버 컴포넌트: 서버에서 렌더링 실행(데이터 보여주기 등 클라이언트와 상호작용 없는 경우)
    - 장점:
        - 서버에서 실행 -> 데이터 요청 지연 줄일 수 있음
        - 서버에서만 동작하므로 보안에 더 자유로워 다양한 종류의 백엔드 리소스 접근 가능
        - 초기로드 속도 향상
        - JS 번들사이즈 축소(HTML이 아닌 특별한 형태로 렌더링되어 클라이언트에 전달 -> 클라이언트로 전달되는 번들 사이즈 감소 가능)
        
        ![image-1.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a75d8b40-50f1-44a0-ab88-8e55a6b10980/1e57a69f-4eb4-4d85-8ee8-b79fd6590b94/image-1.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a75d8b40-50f1-44a0-ab88-8e55a6b10980/1595c880-068a-4cfb-a9d7-c2120b1fe761/image.png)
        
4. 훅
    1. useRouter
        - 클라이언트 훅
        - 페이지 이동 시키기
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
        - 클라이언트 훅
        - url 페이지 폴더 외부에서 url parameter 가져오기(내부에서는 props.params.XX로 가능)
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
        - <Imgae>는 NextJS에서 제공하는 이미지 최적화 컴포넌트
            - 이미지 최적화→ 검색엔진에 노출되기 유리함
        - 브라우저가 페이지 로드하는 동안 이미지 렌더링 시키지 않고, 사용자가 스크롤해서 이미지가 화면에 표시될 때까지 로딩 지연 시킴
            - 페이지 초기 렌더링 성능 향상
    - <Image> src, width, height, alt 필수 넣어야 함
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