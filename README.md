# 아마란스10 경비청구 스튜디오

![아마란스10 경비청구 스튜디오 시작 화면](./assets/expense-startup.png)

**아마란스10의 월별 경비청구를 돕는 Windows 프로그램입니다.** 청구할 달을 선택하면 법인카드 거래를 불러오고, 설정한 기준과 승인된 신청서를 바탕으로 지출정보와 증빙을 준비합니다.

**[Windows 설치 파일 다운로드](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/tag/v0.719)**

## 할 수 있는 일

- **법인카드·식대** · 거래별 용도, 인원, 청구금액을 설정한 기준으로 계산합니다.
- **신청서 증빙** · 승인된 외근·휴일근무·출장 신청서를 PDF로 받아 필요한 거래에 첨부합니다.
- **교통비·통신비** · 교통비 내역을 회사 양식의 엑셀로 만들고, 통신비 청구금액을 설정한 기준으로 계산합니다.
- **청구·진행 확인** · 작성된 금액과 증빙을 검토합니다. 최종 제출은 사용자가 **청구하기**를 눌러 진행하며, 제출 후 청구 내역과 상태를 확인할 수 있습니다.

## 화면 미리보기

![예시 카드 거래, 청구 예정 금액과 경비 입력 항목이 보이는 경비청구작성 화면](./assets/expense-overview.png)

*사용 매뉴얼의 예시 데이터 화면입니다.*

## 설치와 업데이트

1. [v0.71.9 릴리스](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/tag/v0.719)의 **Assets**에서 `Amaranth10-Expense-Claim-Studio-Setup-0.71.9.exe`를 받아 설치합니다. 설치한 뒤 켜면 최신 버전으로 업데이트됩니다. ZIP을 쓰는 경우에는 [최신 릴리스](https://github.com/ProjWaTerFlenk/Ama10-Expense-Claim-Studio-Releases/releases/latest)의 ZIP을 받아 파일 전체를 한 폴더에 풀고 `Amaranth10 Expense Claim Studio.exe`를 실행합니다. ZIP 실행 환경은 Windows 10/11 64비트, Node.js 20 이상, Microsoft Edge WebView2 Runtime입니다.
2. 아마란스10 계정으로 로그인합니다. 프로그램 상단의 **사용 가이드**에서 카드 조회부터 청구까지 화면별로 확인할 수 있습니다.
3. 새 버전이 나오면 상단의 **Update** 버튼으로 파일 검증과 설치를 진행합니다.

## 데이터 저장

카드 내역, 설정, 내려받은 증빙은 각 Windows 사용자의 PC에 보관됩니다. 운임 조회에 개인 API 키가 필요한 경우 프로그램 설정에서 입력할 수 있습니다. 이 저장소에서는 Windows 설치 파일과 업데이트를 배포합니다.
