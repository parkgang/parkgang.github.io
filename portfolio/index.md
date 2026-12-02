---
theme: default
marp: true
---

<style>
/* 기본 테마에서 헤더가 항상 상단으로 가도록 */
section {
  justify-content: flex-start;
}
/* 유틸리티 클래스: 중앙 정렬 */
section.lead {
  align-items: center;
  justify-content: center;
}
/* 유틸리티 클래스: 간지 페이지 */
section.break-slide h2 {
  font-size: 2.3rem;
}
/* 유틸리티 클래스: 사진이 포함되는 페이지의 경우 헤더 여백 */
section.small-header-space h1, h2, h3, h4, h5, h6 {
  margin-bottom: 0;
  padding-bottom: 0;
}
</style>

<style scoped>
section {
  justify-content: flex-end;
}
section h1 {
  font-size: 2.5rem;
}
/* 프로필 이미지가 적당한 간격을 가지도록 */
section > div > figure {
  /* [값은 기본 테마의 CSS 참고](https://github.com/marp-team/marp-core/blob/main/themes/default.scss#L201) */
  margin-right: 78.5px !important;
  margin-bottom: 6rem !important;
}
section > p:last-child {
  font-size: 14px;
}
</style>

<!-- _class: invert -->

![bg right right:40% fit](../img/profile-circle.png)

# 박경은.

Software Engineer
`자부심` `자신감` `탐구심` `기록`

ruddms936@gmail.com · [parkgang.github.io](https://parkgang.github.io/)

---

<style scoped>
section {
  justify-content: flex-end;
}
section h1 {
  font-size: 2.5rem;
}
section > p {
  color: var(--color-fg-subtle);
  font-weight: 200;
}
</style>

<!-- [보통 제목 슬라이드는 페이지네이션 안한다고 하여 적용](https://marpit.marp.app/directives?id=skip-pagination-on-title-slide) -->
<!-- paginate: true -->
<!-- 기본 테마의 invert 일 때 h1 색상 -->
<!-- _backgroundColor: #cee7ff -->

# Contents.

[About Me](#3)
[Archives](#4)
[Skills](#5)
[Projects](#6)
[Remember Me for...](#44)

---

<style scoped>
section h5 {
  margin-top: 0;
}
section p {
  font-size: 0.8rem;
}
</style>

# About Me

##### 한 가지 포지션의 경험보다 넓은 경험을 가지고 있습니다.

`FE` `BE` 으로 포지션을 구분하지 않고 제품을 소유하여 개발해왔습니다.
그렇기에 `User Level` 부터 고려하여 설계, 개발, 운영의 큰 배경을 가지고 제품에 접근할 수 있습니다.

##### 문제가 해결되지 않으면 이유가 궁금해서 엉덩이가 움직이지 않습니다.

`호기심` 과 `탐구심` 이 강한 저를 가장 잘 표현하는 문장입니다.

##### 자신감

주변에서 자신감이 있다는 이야기를 들을 수 있었습니다.
근거 있는 자신감을 통해 팀의 긍정적인 추진력을 부여합니다.

##### 정리와 기록은 내 인생

남들보다 이건 잘한다 싶은 것은 기록입니다.
[개인지식관리(PKM)](/pkm)으로 체계화하여 꾸준히 기록하고 학습하여 성장을 도모합니다.

---

<style scoped>
section .table-layout-container {
  height: 85%;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}
section .table-layout-container div {
  /* TODO: 수식으로 사용할 수 있어야 함 */
  flex-basis: 45%;
  background-color: var(--borderColor-muted);
  border: 1px solid var(--borderColor-default);
  border-radius: 6px;
  padding: 0 0.5rem;
}
section .table-layout-container p {
  font-size: 0.7rem;
}
</style>

# Archives

<div class="table-layout-container">
<div>

##### GitHub

https://github.com/parkgang

소스 코드 저장소입니다.

</div>

<div>

##### concept-container

https://github.com/parkgang/concept-container

`Concept` 검증한 코드를 보관하고 있습니다.

단순히 검증하고 끝내는 것이 아닌 `보관` 을 함으로써 나중에 손쉽게 `재사용` 할 수 있도록 합니다.

</div>

<div>

##### Notion

개인 `DB` 입니다.

마음 같아서는 공개해서 보여드리고 싶지만 `개인정보` 가 포함되어 공개가 어렵습니다. 그래서 어떻게 사용하는지 [개인지식관리(PKM)](/pkm)로 정리해놨습니다.

</div>

<div>

##### Blog

https://parkgang.github.io

정리는 `Notion` 에 하고 공유할 만한 글이 있으면 블로그에 작성합니다.

</div>
</div>

---

<style scoped>
section h5 {
  margin-top: 0;
  margin-bottom: 0.1rem;
}
section code {
  font-size: 60%;
}

section .table-layout-container {
  height: 100%;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 1.8rem;
}
section .table-layout-container div {  
  flex-basis: 45%;
  padding: 0 0.5rem;
}
</style>

# Skills

<div class="table-layout-container">
<div>

##### Language

`TypeScript` `C#` `PHP` `Java`

##### Frontend

`React` `Next.js` `Docusaurus` `MUI` `Recoil` `TanStack Query` `React Hook Form` `Zod` `Playwright`

##### Backend

`Node.js` `Express` `tRPC` `Prisma` `ASP.NET Core` `Spring` `RDBMS`

</div>
<div>

##### DevOps

`Docker` `Azure` `GitHub Actions` `Azure Pipelines`

##### Collaboration

`Git` `GitHub` `Teams` `Notion` `Azure DevOps` `Redmine`

##### Other

`VSCode` `JetBrains` `Vim` `Claude Code`

</div>
</div>

---

<!-- _class: invert lead break-slide -->

# Project.

## 나눔셈

---

# Overview

- 비영리 회계 프로그램으로 전표 데이터 기반 보고서가 빠르게 오차 없이 표시되는 것이 중요했다.
- 각기 다른 보고서를 표시하기 위해서 회계 도메인 지식이 필요했다.
- 이외 ERP 기능은 회계와 연동 된 편의성 기능에 가깝다.
- 미리 계산을 위해 Trigger가 사용되고 데이터 추출 시 Procedure, 어플리케이션 에서 계산이 수행되었다.

---

# 보고서 예시 화면

![w:1010px](<assets/나눔셈 보고서 예시.jpeg>)

---

# 대략적인 보고서 조회 다이어그램

![w:850px](<assets/나눔셈 보고서 조회 시퀀스 다이어그램.jpg>)

---

# DB 성능 개선 포인트

- 보고서 조회 속도 개선 사례 중 DB 부분을 어떻게 개선했는지 소개합니다.
- 실제 동작, 코드를 보지 않고는 이해하기 어렵지만 어떤 식으로 문제를 접근했는지 보실 수 있습니다.

---

# 1. 느린 부분 파악

- `Azure Application Insight` 도입해서 모니터링하려고 했지만 프로그램 버전이 오래되어 문서도 없고 도입 비용이 더 클 것으로 판단.
- 무엇보다 `App` 레이어가 아닌 `DBMS` 문제일 확률이 높아 `Break Point` 찍어가며 확인
- 조회 날짜를 1일 간격으로 줄여서 확인
- 아래의 부분에서 속도가 느린 것을 확인
  ```java
  pSql.put("SQL", sql_0 + sql_2 + " SELECT * FROM X_TBL");
  accountDao.getAccSelectTmpQuery1(pSql);
  ```

---

<style scoped>
section {
  font-size: 22px;
}
</style>

# 2. 느린 쿼리 분석

- 쿼리를 실행하는 옵션이 문제가 없는지 확인
  - `iBATIS` 의 쿼리 중 `remapResults="true"` 옵션이 문제가 있는지 조사
  - `WITH` 구분을 이용해서 어떻게 사용하는지 찾아봄
- 쿼리는 전체 데이터 조회 후 절차적으로 CTE 가공 쿼리 였으며 각각의 CTE 부분을 단계별로 찍어보며 확인
  - `X4_TBL` 까지는 1초 이내로 빠르며 이후 부터 느려집니다.
  - `X4_TBL` 의 결과가 많아서 그런가 조회하니 `10m 49s` 걸려 `22888` 조회됨. 다시 호출하니까 `2s` 이내로 매우 빨라짐
  - `X5_TBL` 조회 시간은 `9m 35s`. 다시 호출하면? `9m 43s` 으로 빠르지 않음
  - `X4_TBL` 까지 테이블을 만들고 `X5_TBL` 를 조회하면?
    - `X4_TBL` 테이블 생성까지 `9m 32s` 걸림
      - 생성된 테이블로 `Select` 는 `1s` 이하로 빠름
    - `X4_TBL` 테이블 된 것으로 `X5_TBL` 조회하니 `1s` 이하로 빠름
- 1차 결과
  - `WITH` 으로 연속된 쿼리가 느린 문제
  - `WITH` 의 일부분을 `Table` 화 시킨 후 수행하니 빠름

---

<style scoped>
section {
  font-size: 25px;
}
</style>

# 3. 클라이언트, 서버 코드 분석

- 클라이언트 흐름
  - 검색 시 각 조건에 맞게 `ajax` 호출 후 `ListResultData` 를 통해 각 조건에 맞게 `jqGrid` 으로 렌더링
  - `getGridData` 에서 필터 조건에 맞게 EndPoint는 모두 다름.
- 각 컨트롤러 동작
  - `?_AAX` 서비스 → `sql_1 = getOperational_ListMonth_1_ym1(pPar);` 으로 쿼리가 조립됨
  - `?_ym1` 함수는 `sql = "X1_TBL AS ()";` 형식으로 `CTE` 형식 쿼리를 반환함
  - 여러 개의 `CTE` 쿼리를 `sql +=""` 형식으로 쭉 이어붙여서 한번의 `Select` 값을 반환함
    - 서비스 종류가 많은데 모든 서비스 이 패턴으로 진행된다고함
    - 주의할 것은 `Service` 에 딱 한번의 쿼리는 아님. 중간 중간 임시 테이블을 위해서 실행되는 쿼리들이 있음

---

<style scoped>
section {
  font-size: 23px;
}
</style>

# 4. 문제 확인

- 정보
  - `ACC_SLIPSUM_D` 4,359,315 개
- Index 부여 쿼리
  - `ACC_SLIPSUM_D` 테이블 복사
  - 복사된 테이블에 Index 생성
- Note
  - `Index` 추가 없이 `SQ_SUMSESS1` , `SQ_SUMSESS2` 컬럼만 추가해도 `4s` 정도로 빠름
    - 그치만… `Index` 타면 500ms 이하로 훨씬 빠름
  - `SQ_SUMSESS1` , `SQ_SUMSESS2` 에 대해서 처음 만드는 `Index` 는 5분 정도로 느리지만 이후 만드는 `Index` 는 15s 정도로 빠름
  - `Index` `SQ_SUMSESS1` , `SQ_SUMSESS2` 중 하나라도 없으면 조회되지 않은 정도로 느려짐
- 결론
  - `SQ_SUMSESS1` , `SQ_SUMSESS2` 컬럼만 추가해도 쿼리 응답이 올 정도로 개선이 된다.
  - `Index` 는 `SQ_SUMSESS1` , `SQ_SUMSESS2` 2개 모두 있어야 빠르다. 하나만 있으면 안된다.

---

# 클라이언트 개선 포인트

- 보고서 조회 속도 개선 사례 중 클라이언트 부분을 어떻게 개선했는지 소개합니다.
- 실제 동작, 코드를 보지 않고는 이해하기 어렵지만 어떤 식으로 문제를 접근했는지 보실 수 있습니다.

---

# 느린 부분 확인

- HTTP 응답은 빠른데 렌더링 되는 속도가 느린부분 확인되어 분석해봄
- 문제는 Client 이기 때문에 느린 PC는 더욱 느릴 것
- 검색 버튼 눌러서 화면에 표시되기 까지 시간 측정 해보니 `row` 개수가 많아 질수록 느려짐
  - 여기서 `row` 는 `/acc/ajaxGetOperationalListMonth` 의 응답 중 `result.data1` 개수를 말함
  - row 194 3.5초
  - row 388 7초
  - row 582 13초
  - row 776 30초

---

# 웹 브라우저 성능 분석

AJAX 호출 시 측정

![alt text](<assets/나눔셈 웹 성능 분석1.png>)

---

# 웹 브라우저 성능 분석

AJAX success가 많이 반복되길래 result 값 긴 것 복사해서 하드 코딩 후 테스트하니까 똑같이 느림
즉, AJAX 때문은 아닌 것. success 가 많아서 반복 호출되는 것 같지만 BreakPoint 및 console.log 를 찍어보았을때 그렇지 않았으며 성능 도구가 논리적 단위로 나눠놓은 듯

![alt text](<assets/나눔셈 웹 성능 분석2.png>)

---

# 문제 파악

- ListDecorateData 때문으로 운영성과표의 bold, row 색상을 칠해주는 함수임
- jqGrid 렌더링 완료 후 gridComplete 함수로 호출 됨
- row 개수 만큼 반복적으로 순회하면서 jqGrid 를 호출해서 계속 리렌더링하기 때문에 Cost가 매우 높음
- 웹 브라우저 성능의 아래의 방법으로 찾음

![alt text](<assets/나눔셈 웹 성능 분석3.png>)

---

<!-- _class: invert lead break-slide -->

# Project.

## 나눔셈 모던화 프로젝트

---

# Overview

- 기존에 있던 비영리회계 ERP 제품의 퍼포먼스 이슈를 해결하기 위해서 시작
- 기존 회계 프로그램의 기능을 이해하고 요구사항을 뜯어내 제품 개발
- 웹앱으로 개발되었으며 사용자가 회계 작업을 편리하게 할 수 있도록 기능 제공
- 당시 모던한 기술과 개발 프로세스를 이용하여 현대적인 개발을 경험할 수 있었음
- 도메인 지식의 중요성을 느끼고 얕은 회계 도메인 경험

---

<!-- _class: small-header-space -->

# 주요 화면

###### 사원 수정

기초 정보인 사용자를 생성하고 수정하는 `양식` `UI` 입니다.

![w:750px](<assets/나눔셈-사원 수정.png>)

---

<!-- _class: small-header-space -->

# 주요 화면

###### 대체전표 수정

해당 제품에서 사용되는 원자 데이터입니다.

![](<assets/나눔셈-대체전표 수정.png>)

---

<!-- _class: small-header-space -->

# 주요 화면

###### 합계잔액시산표

전표를 기반으로 계산된 보고서입니다.

![w:750px](assets/나눔셈-합계잔액시산표.png)

---

<!-- _class: small-header-space -->

# 주요 화면

###### 회계단위 수정

보고서의 기준 범위를 잡기 위한 데이터입니다.

![w:750px](<assets/나눔셈-회계단위 수정.png>)

---

<!-- _class: small-header-space -->

# 주요 화면

###### 계정과목관리

전표의 카테고리를 부여할 수 있는 데이터입니다.

![w:750px](assets/나눔셈-계정과목관리.png)

---

# E2E Test

`Playwright` 를 사용해 E2E Test를 진행하며 개발했습니다.

<video width="750" controls>
  <source src="./assets/나눔셈-playwright e2e test.mov" />
</video>

---

# 얻은 경험

- 팀으로써 일한다는 것이 무엇인지, 어떻게 협업해야 하는지
- 왜, 각 레이어를 분리해야 하는지 (e.g. 비즈니스 로직 분리)
- 왜, KISS(Keep it small and simple) 가 중요한지
- Client-Server-Model에 대한 Insight가 깊어지고 제품 설계 능력에 대해서 큰 시야 경험
- E2E Test와 같은 Test의 모범에 대해서 배우고 경험
- 도메인 지식의 중요성과 도메인 지식을 다루는 애플리케이션 개발 경험 및 얕은 회계 도메인 획득

---

<!-- _class: invert lead break-slide -->

# Project.

## 메일나라 프로모션 사이트 개편

---

# Overview

- 기존 프로모션 사이트의 기능 변경을 최소화한 상태로 모던 스택으로 전환을 통해 회원가입 및 서비스 신청 흐름 간소화를 위한 프로젝트
- `SSR` , `SEO` , `반응형` 을 고려해야 함
- `MUI` 를 이용하여 `반응형` 을 만들어보고 `커스텀 마이징` 을 통해 `룩앤필` 을 맞춰보는 경험함

---

# 주요 화면

아래의 화면은 `MUI` 으로 개발되었습니다.
`Breakpoints` 에 따라 `Grid` 를 이용하여 반응형이 구현되어 있습니다.

| `xl`                                                  | `lg`                                                  | `sm`                                                  |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| ![w:315px](<assets/메일나라 프로모션-홈 화면 xl.png>) | ![w:220px](<assets/메일나라 프로모션-홈 화면 lg.png>) | ![w:170px](<assets/메일나라 프로모션-홈 화면 sm.png>) |

---

# 주요 화면

동일한 양식이더라도 더 나은 `UI` 으로 개선했습니다.

| before                                                                 | after                                                                 |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------- |
| ![w:230px](<assets/메일나라 프로모션-제안서 다운로드 form before.png>) | ![w:240px](<assets/메일나라 프로모션-제안서 다운로드 form after.png>) |

---

# 얻은 경험

- 높은 생산성과 룩앤필을 잡기 위하여 서드파티 컴포넌트를 사용하면서 얻는 이점과 커스텀 마이징 태크닉을 획득
- 컴포넌트 및 스타일 설계를 위해서 `MUI` 를 도입했는데 `MUI` 의 `System` 으로 개발을 하면서 협업을 위해 필요한 기능이 무엇인지 좋은 디자인 시스템이란 무엇인지 경험할 수 있었음
- `프로모션 사이트` 로써 기대하는 것으로 `SEO` 와 여러 `분석 스크립트` 가 존재한다는 것을 알게 됨
- 사내 개발팀과 협업하면서 질의응답 커뮤니케이션에 대해 경험할 수 있었으며 어떻게 질문을 해야 내가 원하는 정보를 얻을 수 있는지 깨달을 수 있었음
- `reCAPTCHA` 를 언제, 왜 해야 하는지 원리적 이해

---

<!-- _class: invert lead break-slide -->

# Project.

## 현대백화점

---

# Overview

- `Microsoft 365` 의 아쉬운 기능을 해결하기 위해 보안 파일 뷰어, 조직도, 등 Third Party 개발 프로젝트

---

# 주요 개선점

###### UX 개선 전

클릭 시 `Blocking` 이 발생하여 오랜 시간 동안 사용자가 아무것도 하지 못하는 것을 볼 수 있습니다.

<video width="650" controls>
  <source src="./assets/현대백화점-UX 개선 전.mp4" />
</video>

---

# 주요 개선점

###### UX 개선 후

`Skeleton UI` 으로 필요한 부분만 로드 표시를 해주고, 이동 시에는 `ProgressBar` 를 이용해 `Non-Blocking` `UX` 로 대폭 개선하였습니다. 다른 곳으로 새롭게 이동 시 네트워크 탭에서 `HTTP` 요청이 취소되는 것을 볼 수 있습니다.

<video width="600" controls>
  <source src="./assets/현대백화점-UX 개선 후.mp4" />
</video>

---

<!-- _class: invert lead break-slide -->

# Project.

## Belf

---

# Overview

- 대학교 졸업 과제로 진행된 사용자의 코스를 공유하는 Todo 서비스입니다.
- 총 4명으로 진행되었으며 졸업작품 전시회에서 최우수작 수상하였습니다.
- 빈약 하더라도 여러 기술을 넣고 통합하기 위해서 각각의 기술을 이해하고 그것이 실제로 제품이 수행되는 것을 보고 많은 경험을 할 수 있었습니다.
- [Issue](https://parkgang.notion.site/Issue-e38806db386346448681eb165327031f?pvs=4) 에 관련 `트러블 슈팅` 내용을 정리해놓았습니다.
- [서비스 사용 매뉴얼](https://parkgang.notion.site/36f01d56dff643dfa1db264e33f18d7d) 을 살펴볼 수 있습니다.
- 관련된 글이에요.
  - [MSA로 개발해 본 Belf 프로젝트 회고](/blog/2021/12/26/belf-project-retrospective/)
  - [aks, GitHub, slack으로 워크플로우 구축하기](/series/workflows-with-aks-github-slack/)
  - [k8s의 EXTERNAL-IP는 Azure에서 어떻게 처리될까?](/blog/2021/12/06/how-is-k8s-external-ip-handled-in-azure/)

---

# 다이어그램

![w:1000px](assets/belf-diagram.png)

---

# Demo

###### Desktop

<video width="800" controls>
  <source src="./assets/belf-desktop demo.mp4" />
</video>

---

# Demo

###### Mobile

<video width="220" controls>
  <source src="./assets/belf-mobile demo.mp4" />
</video>

---

<!-- _class: invert lead break-slide -->

# Remember Me for...

---

<style scoped>
section p {
  font-size: 90%;
}
</style>

# Remember Me for...

![bg right right:38% fit](<assets/me-일몰 사진.jpeg>)
![bg vertical fit](<assets/me-자전거 사진.jpeg>)

흥미롭게 보셨나요? 저의 매력은 여기서 끝이 아닙니다.

`개발` 외적으로도 `사진 찍기` , `운동` 등 저는 더 많은 매력을 가지고 있습니다.

그리고 제가 가진 끊임없는 학습에 대한 열정은 이 페이지들에서 다 담기 어려울 정도입니다.

더욱 자세한 저의 모습은 `면접` 에서,
더 나아가 `함께 일하는 동료` 로써 보여드리도록 하겠습니다.

---

<style scoped>
section h1 {
  font-size: 2.5rem;
}
</style>

<!-- _class: invert lead -->
<!-- _paginate: false -->

# 감사합니다.

a.k.a [parkgang](https://parkgang.github.io/)
