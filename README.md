<div align="center">

<p>
<a href="https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/latest">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-dark.png">
  <img src="./assets/cover-light.png" alt="경비청구 스튜디오. 법인카드 내역부터 증빙, 청구까지 한 화면에서." width="100%">
</picture>
</a>
</p>

[![최신 버전](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FProjWaTerFlenk%2FAma10-Expense-Claim-Studio-Releases%2Freleases%2Flatest%2Fdownload%2Fupdate.json&search=%22version%22%3A%5Cs*%22(%5Cd%2B)%5C.(%5Cd%5Cd)(%5Cd)%22&replace=%241.%242.%243&label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=1D5BD8)](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/latest) ![Windows 10·11 64비트](https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20(64%EB%B9%84%ED%8A%B8)-51627C) ![관리자 권한 필요 없음](https://img.shields.io/badge/%EA%B4%80%EB%A6%AC%EC%9E%90%20%EA%B6%8C%ED%95%9C-%ED%95%84%EC%9A%94%20%EC%97%86%EC%9D%8C-51627C)

<a href="https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/download/v0.719/Amaranth10-Expense-Claim-Studio-Setup-0.71.9.exe"><img src="./assets/download.png" alt="Windows 설치 파일 받기" width="300"></a>

[설치 방법](#설치) · [바뀐 내용](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases) · [자주 묻는 질문](#자주-묻는-질문)

</div>

## 한 달 경비청구를 한 화면에서

아마란스10으로 경비를 청구하는 사람을 위한 Windows 프로그램입니다. 청구할 달을 고르면 법인카드 거래를 불러오고, 정해 둔 기준과 승인된 근태신청서로 용도·인원·금액·증빙을 채웁니다. 사용자는 표를 확인하고 필요한 곳만 고친 뒤 청구합니다.

| 메뉴 | 하는 일 |
| :-- | :-- |
| **경비청구작성** | 카드 거래를 표로 보고 확인할 것만 고쳐 한 번에 등록 |
| **경비&nbsp;입력&nbsp;설정** | 가맹점·시간 같은 조건별로 용도와 내용을 미리 정하기 |
| **근태신청서** | 외근·파견근무·출장·휴일근무 신청서를 PDF로 받아 식대 증빙에 첨부 |
| **외근지별&nbsp;식대&nbsp;기준** | 달마다, 외근지마다 1인 기준액과 함께 먹은 사람 정하기 |
| **통신비** | 요금청구서 금액을 넣으면 청구금액 계산 |
| **교통비** | 역을 고르면 운임을 계산하고 회사 양식 엑셀 만들기 |
| **청구내역조회** | 제출한 내역과 진행 상태 확인 |

## 화면

### 근태신청서

버튼 하나로 이 달에 승인된 신청서를 모두 받습니다. 날짜와 방문처를 읽어 두었다가 그날 식대에 증빙으로 붙입니다.

<img src="./assets/forms.png" alt="외근, 휴일근무, 파견근무, 출장 신청서가 날짜별로 정리된 근태신청서 화면" width="100%">

### 외근지별 식대 기준

결제금액으로 인원을 계산할지, 1인 한도로 청구할지 고릅니다. 금액이나 함께 먹은 사람이 다른 외근지만 따로 정하면 됩니다.

<img src="./assets/meals.png" alt="중식대, 석식대, 기타식대의 공통 기준과 외근지별 기준을 정하는 화면" width="100%">

### 교통비

외근 일정으로 초안을 만들고, 출발역과 도착역을 고르면 운임이 계산됩니다. 확인한 내역은 엑셀 증빙이 되어 함께 등록됩니다.

<img src="./assets/transport.png" alt="지하철 출발역과 도착역, 방문처를 정리한 교통비 엑셀 작성 화면" width="100%">

<sub>화면의 이름·업체·금액은 모두 예시입니다.</sub>

## 사용 순서

<a href="./assets/flow-light.png">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-dark.png">
  <img src="./assets/flow-light.png" alt="로그인(QR 인증), 달 선택, 카드내역 불러오기, 확인하고 필요한 곳 수정, 실행(지출정보 등록), 청구하기(최종 제출) 순서" width="100%">
</picture>
</a>

**실행**은 용도·금액·증빙을 그룹웨어에 등록하는 단계이고, 최종 제출은 사용자가 **청구하기**를 눌러야 진행됩니다.

## 설치

1. [설치 파일](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/download/v0.719/Amaranth10-Expense-Claim-Studio-Setup-0.71.9.exe)을 받아 실행합니다.
2. 바탕화면이나 시작 메뉴에서 **Amaranth10 Expense Claim Studio**를 켭니다. 이때 최신 버전으로 업데이트됩니다.
3. 아마란스10 계정으로 로그인하고 모바일 앱으로 QR 인증을 합니다.

처음이라면 화면 위 **사용 가이드**를 눌러 보세요. 카드 조회부터 청구까지 화면을 따라가며 알려 줍니다.

### 업데이트

새 버전은 뒤에서 미리 받아 두고, 다음에 켤 때 로그인하기 전에 설치합니다. 바로 쓰고 싶으면 설치 화면에서 **나중에**를 누르세요. 쓰는 중에는 화면 위에 업데이트 단추로만 알립니다.

## 자주 묻는 질문

<details>
<summary><b>설치 파일이 왜 0.71.9인가요?</b></summary>
<br>

처음 한 번만 쓰는 설치 파일이라 새 버전마다 만들지 않습니다. 설치한 뒤 켜면 최신 버전으로 바뀝니다.

</details>

<details>
<summary><b>업데이트를 직접 고르고 싶어요.</b></summary>
<br>

**프로그램 설정**에서 자동 업데이트를 끄면 됩니다. 새 버전이 나오면 화면 위 단추로 알리고, 누르면 바뀐 내용을 본 뒤 설치할 수 있습니다.

</details>

<details>
<summary><b>설치하지 않고 ZIP으로 쓸 수 있나요?</b></summary>
<br>

[최신 릴리스](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/latest)의 ZIP을 새 폴더에 모두 풀고 `Amaranth10 Expense Claim Studio.exe`를 실행하세요. ZIP으로 쓸 때는 Node.js 20 이상과 Microsoft Edge WebView2 Runtime이 PC에 있어야 합니다. 설치 파일을 쓰면 따로 준비할 것이 없습니다.

</details>

<details>
<summary><b>내 자료는 어디에 저장되나요?</b></summary>
<br>

설정, 받은 증빙, 엑셀 초안은 내 PC의 Windows 사용자 폴더에 보관합니다. 비밀번호와 로그인 정보는 파일로 저장하지 않습니다. 이 저장소에는 설치 파일과 업데이트만 올라옵니다.

</details>

<details>
<summary><b>AI가 내 결제 내역을 보나요?</b></summary>
<br>

기본은 꺼져 있습니다. **ONE AI 추천**을 직접 켠 경우에만, 정해 둔 조건으로 용도를 정하지 못한 결제의 가맹점 이름, 결제 시각, 금액대 같은 정보를 그룹웨어 ONE AI로 보냅니다. 이름·고객사·카드번호·날짜·정확한 금액은 보내지 않습니다.

</details>
