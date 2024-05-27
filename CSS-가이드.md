## Sass(module.scss) vs styled-components
### Sass+module
**Sass(Syntactically Awesome Style Sheets)**
- CSS pre-processor
    - CSS를 확장하는 스크립팅 언어( 컴파일러를 통해 브라우저에서 사용할 수 있는 css 형태로 변환된다.)
    - 복잡한 작업 쉽게 할 수 있게 해준다.
    - 코드 재활용성을 높인다.
    - 코드 가독성 높여서 유지보수가 용이하다.
- SCSS
    - Sass 버전 3이상부터 주 문법이 .scss로 변경되었다.
    - css의 상위 집합이다.
        - css와 동일한 문법이다.
        - SASS 기능이 추가 되었다.
            - 1.변수(`$` 사용)
                - 변수 범위가 존재하고, 전역 사용시 `!global`을 이용한다.
                
                ```scss
                //ex
                $primary-color: #333;
                
                body {
                  $primary-color: #eee;
                  background-color: $primary-color;
                }
                
                p {
                  color: $primary-color;
                }
                //css 컴파일시
                body {
                  background-color: #eee;
                }
                
                p {
                  color: #333;
                }
                ```
                
            - 2.수학 연산자
                - `+`, `-`, `/`, `*`, `%`, `==`, `!=` 사용가능하다.
                - `+`, `-` 사용 시 단위 통일이 필요하다.
                    - calc() 사용 시 가능하다.
                
                ```scss
                .container { width: 100%; }
                
                article[role="main"] {
                  float: left;
                  width: 600px / 960px * 100%;
                }
                
                aside[role="complementary"] {
                  float: right;
                  width: 300px / 960px * 100%;
                }
                ```
                
            - 3.내장함수
                
                ```scss
                $buttonColor: #2ecc71;
                $buttonDark: darken($buttonColor, 10%);
                $buttonDarker: darken($buttonDark, 10%);
                ```
                
            - 4.중첩
                - 중첩 최대 2~3회까지만 가능하다.
                
                ```scss
                a {
                  color: black;
                  &:hover {
                    text-decoration: underline;
                    color: gray;
                  }
                  h1 {
                        color: red;
                    }
                }
                ```
                
            - 5.Import(불러오기)
            `@import "layout.scss";`
                - .scss 없어도 가능하다.
            - 6.Extend(상속)
                
                ```scss
                .box {
                  border: 1px solid gray;
                  padding: 10px;
                  display: inline-block;
                }
                
                .success-box {
                  @extend .box;
                  border: 1px solid green;
                }
                //css
                .box, .success-box {
                  border: 1px solid gray;
                  padding: 10px;
                  display: inline-block;
                }
                
                .success-box {
                  border: 1px solid green;
                }
                ```
                
            - 7.Mixin
                - extend와 비슷하지만 argument(인수)를 받을 수 있다.
                - mixin선언 시 `@mixin` directive를 사용할 수 있다.
                - 사용 시 `@include` directive 사용할 수 있다.
                
                ```scss
                @mixin media($queryString){
                    @media #{$queryString} {
                      @content;
                    }
                }
                
                .container {
                    width: 900px;
                    @include media("(max-width: 767px)"){
                        width: 100%;
                    }
                }
                //css
                .container {
                  width: 900px;
                }
                @media (max-width: 767px) {
                  .container {
                    width: 100%;
                  }
                }
                ```
                
            - 8.Function
                - function `@return` directive를 통해 값을 반환한다.
                
                ```scss
                @function calc-percent($target, $container) {
                  @return ($target / $container) * 100%;
                }
                
                @function cp($target, $container) {
                  @return calc-percent($target, $container);
                }
                
                .my-module {
                  width: calc-percent(650px, 1000px);
                }
                //css
                .my-module {
                  width: 65%;
                }
                ```
**Module**
- .module.scss or .module.css를 사용한다.
- 컴포넌트에 css파일을 불러올 때, 클래스 이름들이 고유해진다. 따라서 중복 걱정이 없다.(예를 들어 box.module.scss의 box와 table.module.scss의 box 구분이 가능하다.)
    
    ```scss
    import {styles} from 'box.module.scss`;
    
    <div className = {styles.Box}></div>
    
    //로드 전 클래스 이름: Box
    //로드 후 클래스 이름: src_module_Box
    ```
    
- Sass 문법 + 모듈의 고유한 이름 사용
**styled-components**
- CSS in JS(JS안에 CSS를 작성)
    - 비슷한 예시로 emotion과 styled-jsx 존재한다.
- props
    
    ```scss
    import styled from 'styled-components';
    
    const Circle = styled.div`
      width: 5rem;
      height: 5rem;
      background: ${props => props.color || 'black'};
      border-radius: 50%;
    `;
    
    function App() {
      return <Circle color="blue" />;
    }
    
    export default App;
    ```
    
- polished(lighten(), darken()과 비슷하다.)
    - npm add polished
    
    ```scss
    import React from 'react';
    import styled from 'styled-components';
    import { darken, lighten } from 'polished';
    
    const StyledButton = styled.button`
      /* 공통 스타일 */
      display: inline-flex;
      outline: none;
      border: none;
      border-radius: 4px;
      color: white;
      font-weight: bold;
      cursor: pointer;
      padding-left: 1rem;
      padding-right: 1rem;
    
      /* 크기 */
      height: 2.25rem;
      font-size: 1rem;
    
      /* 색상 */
      background: #228be6;
      &:hover {
        background: ${lighten(0.1, '#228be6')};
      }
      &:active {
        background: ${darken(0.1, '#228be6')};
      }
    
      /* 기타 */
      & + & {
        margin-left: 1rem;
      }
    `;
    
    function Button({ children, ...rest }) {
      return <StyledButton {...rest}>{children}</StyledButton>;
    }
    
    export default Button;
    ```
    
- dialog(주변 shadow + 모달)
    ```
    import React from 'react';
    import styled from 'styled-components';
    import Button from './Button';

    const DarkBackground = styled.div`
    position: fixed;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0, 0, 0, 0.8);
    `;

    const DialogBlock = styled.div`
    width: 320px;
    padding: 1.5rem;
    background: white;
    border-radius: 2px;
    h3 {
        margin: 0;
        font-size: 1.5rem;
    }
    p {
        font-size: 1.125rem;
    }
    `;

    const ButtonGroup = styled.div`
    margin-top: 3rem;
    display: flex;
    justify-content: flex-end;
    `;

    function Dialog({ title, children, confirmText, cancelText }) {
    return (
        <DarkBackground>
        <DialogBlock>
            <h3>{title}</h3>
            <p>{children}</p>
            <ButtonGroup>
            <Button color="gray">{cancelText}</Button>
            <Button color="pink">{confirmText}</Button>
            </ButtonGroup>
        </DialogBlock>
        </DarkBackground>
    );
    }

    Dialog.defaultProps = {
    confirmText: '확인',
    cancelText: '취소'
    };

    export default Dialog;
    ```

## 출처
[벨로퍼트와 함께 하는 모던 리액트](https://react.vlpt.us/styling/03-styled-components.html)