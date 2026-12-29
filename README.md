**한국어** · [English](README.en.md)

# iM your mate · iM뱅크 인앱 AI 기획

**잔액은 앱을 열면 바로 보이는데, 은행 AI는 언제 필요할까?**

**최종문서 4종 · PDF**

1. [금융 AI 조사보고서](https://github.com/yf560/im-bank-ai/blob/main/reports/01-financial-ai-research.pdf) · 13쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/01-financial-ai-research.pdf)
2. [기획안 핵심요약](https://github.com/yf560/im-bank-ai/blob/main/reports/02-proposal-summary.pdf) · 2쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/02-proposal-summary.pdf)
3. [서비스기획안](https://github.com/yf560/im-bank-ai/blob/main/reports/03-service-plan.pdf) · 12쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/03-service-plan.pdf)
4. [프로토타입 구현검증보고서](https://github.com/yf560/im-bank-ai/blob/main/reports/04-prototype-verification.pdf) · 9쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/04-prototype-verification.pdf)

[팀 원본 코드](https://github.com/Seongmin1223/iM_Your_Mate)

![똑디 선배를 선택하고 전세대출 상담을 열어 사전 입력된 항목을 확인하는 화면](images/mate-ko.png)

*2026년 미래내일 일경험 사업(프로젝트형)의 청년 일경험 프로젝트 수행 결과물입니다.*

“월세에서 전세로 옮겨도 될까?”라는 고민은 대출 메뉴를 찾는 것만으로 풀리지 않습니다. 매달 내는 월세와 대출 이자를 비교하고, 계약 전에 확인할 사항도 챙겨야 합니다.

iM뱅크 일경험 팀은 국내외 금융 AI 서비스 8개와 iM뱅크 앱의 이용 흐름을 비교했습니다. 조회·송금처럼 고객이 할 일을 이미 아는 경우에는 익숙한 버튼을 유지하고, 여러 조건을 따져야 할 때는 AI가 상담부터 신청 준비까지 이어서 돕는 방안을 제안했습니다.

제가 구현한 전세대출 시나리오에서는 상담 내용을 신청서 초안에 이어 쓰되, 고객의 동의와 은행의 심사가 필요한 지점을 화면에 구분했습니다.

| 단계 | 구현한 내용 |
| --- | --- |
| 신청 준비 | [대화에서 기억한 소득 정보를 초안에 반영하고](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f), 빈 항목은 사용자가 선택해 채우도록 했습니다. |
| 확인과 동의 | [전세대출과 예금담보대출 초안](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c)에 동의 절차를 넣고 AI가 준비할 수 있는 범위를 표시했습니다. |
| 진행 상황 | [단계별 진행 화면](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a)에서 AI의 서류 준비, 공공기관을 통한 확인, 은행 심사를 구분했습니다. |

계좌와 대출 조건은 시연용 예시이며 실제 신청이나 심사는 진행되지 않습니다.
