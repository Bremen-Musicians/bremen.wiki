## FFmpeg를 사용하기 위해서는 SharedArrayBuffer 사용 필요

- 보안으로 인해 브라우저에서 막아 놓았다.
- 해결
    - 미들웨어에 COEP, COOP 설정을 추가한다.
    
    ```tsx
    import {NextResponse} from 'next/server';
    import type {NextRequest} from 'next/server';
    
    // eslint-disable-next-line @typescript-eslint/no-unused-vars
    export function middleware(request: NextRequest) {
      const response = NextResponse.next();
      response.headers.set('Cross-Origin-Opener-Policy', 'same-origin');
      response.headers.set('Cross-Origin-Embedder-Policy', 'require-corp');
      return response;
    }
    
    export const config = {
      matcher: '/upload/:path*',
    };
    
    ```
    

## 새로운 문제 발생

- COEP로 인해 출처가 다른 리소스를 사용할 수 없다
- 해결
    - by 클로드
        
        `SharedArrayBuffer`와 특정 url로 시작하는 리소스를 사용해야 할 경우, 서버 측에서 CORS(Cross-Origin Resource Sharing) 설정 변경이 필요하다
        
        Amazon S3에서 CORS를 설정:

        1. S3 권한의 버킷 정책 편집기에 다음 내용을 추가한다.
        
        ```json
        {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": "*",
                    "Action": "s3:GetObject",
                    "Resource": "arn:aws:s3:::<your-bucket-name>/*"
                },
                {
                    "Effect": "Allow",
                    "Principal": "*",
                    "Action": "s3:ListBucket",
                    "Resource": "arn:aws:s3:::<your-bucket-name>",
                    "Condition": {
                        "StringLike": {
                            "aws:Referer": [
                                "http://<your-domain>/*",
                                "https://<your-domain>/*"
                            ]
                        }
                    }
                }
            ]
        }
        
        ```
        2. CORS 규칙을 추가한다:
        
        ```xml
        <?xml version="1.0" encoding="UTF-8"?>
        <CORSConfiguration xmlns="<http://s3.amazonaws.com/doc/2006-03-01/>">
            <CORSRule>
                <AllowedOrigin>https://<your-domain></AllowedOrigin>
                <AllowedMethod>GET</AllowedMethod>
                <AllowedHeader>*</AllowedHeader>
            </CORSRule>
        </CORSConfiguration>
        
        ```
        주의할 점: `SharedArrayBuffer`는 HTTPS 환경에서만 작동한다.
            - 로컬환경 테스트 불가하다.
        
- **해결방안(COOP, COEP)**
    - by claude
       
        COOP와 COEP 정책이 적용시, S3 버킷에 다음과 같은 추가 헤더를 설정해야 한다.:
        
        ```
        Cross-Origin-Opener-Policy: same-origin
        Cross-Origin-Embedder-Policy: require-corp
        
        ```
        1. 메타데이터 값과 키값에 추가한다