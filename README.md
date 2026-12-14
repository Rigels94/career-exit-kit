<!-- markdownlint-disable -->
<!-- prettier-ignore-start -->
# 퇴사 전 경력 챙기기 (career-exit-kit)

퇴사하면 회사 메일과 사내 시스템에 접근할 수 없게 됩니다. 그 전에 놓치기 쉬운 '내 것'을 챙기도록 돕는 Claude 플러그인입니다. 회사 자료 원본은 옮기지 않습니다. 원본 대신 처음부터 가린 기록을 남깁니다.

## English summary

A Claude plugin for employees in Korea who are preparing to leave a job. It helps them keep what is legitimately theirs before their access to company systems ends:

1. Career case notes written from the user's own recollection, with confidential company information and other people's personal data left out from the start.
2. A checklist for moving personal accounts that are tied to a work email address, work phone number, or work device.
3. Guidance and request templates for documents the employer must issue under Korean law (such as the employment certificate), and for written permission to use work results in a portfolio.

The plugin never exports, copies, or anonymizes company data, and it declines requests to do so. It contains only instructions (SKILL.md files and one reference file). It has no code, no MCP servers, and no network access, and it neither stores nor sends any data.

## 스킬

- **career-case-notes (경력 사례 노트):** 기억으로 설명한 업무를 경력기술서·면접·포트폴리오용 사례 노트로 정리합니다. 회사 기밀과 남의 개인정보는 가림 기준표로 처음부터 뺍니다. 재직 중에도 분기마다 쓸 수 있습니다.
- **personal-account-migration (개인 계정 이전):** 회사 메일·회사 전화번호·회사 기기에 묶인 개인 계정과 2단계 인증을 개인 수단으로 옮기는 체크리스트를 만듭니다.
- **company-requests (회사에 요청할 것):** 경력증명서·근로계약서·임금명세서·원천징수영수증 같은 본인 서류를 받는 곳과 기한, 근거 조문을 정리합니다. 서류 요청 글과 포트폴리오 사용 허락 요청 글도 씁니다.

## 쓰는 법

- 하고 싶은 일을 말로 요청하면 Claude가 맞는 스킬을 불러옵니다. 아래 '예시 프롬프트'를 참고하세요.
- Claude Code에서는 슬래시 명령으로 바로 부를 수 있습니다: `/career-exit-kit:career-case-notes`, `/career-exit-kit:personal-account-migration`, `/career-exit-kit:company-requests`
- 스킬 하나를 마치면 응답 끝에 나머지 두 스킬을 안내합니다. 마지막 근무일이 정해졌다면 개인 계정 이전부터 하세요. 회사 기기·메일이 있어야 하는 일이 있습니다.

## 하지 않는 것

- 회사 문서·메신저·티켓·코드·데이터를 내려받거나 옮기거나 익명화하지 않습니다. 이런 요청은 이유를 설명하고 거절합니다.
- 사용자가 붙여 넣은 회사 자료 원문으로 노트를 만들지 않습니다.
- 법률 판단, 분쟁 문서·사직서 작성, 실업급여·퇴직금·세금 판정은 하지 않습니다. 고용노동부 고객상담센터(국번 없이 1350)나 노무사 상담을 안내합니다.

## 데이터 처리

- 이 플러그인은 지시문(SKILL.md)과 참고 문서만 담고 있습니다. 실행하는 코드, MCP 서버, 외부 연결이 없습니다.
- 플러그인은 데이터를 저장하거나 외부로 보내지 않습니다. 대화 내용은 사용 중인 Claude 서비스의 정책을 따릅니다.
- 회사 자료를 Claude에 붙여 넣는 것만으로도 회사 보안 규정에 걸릴 수 있습니다. 노트는 본인 말로 설명해서 만드세요.
- 개인정보 처리 안내: [Privacy](https://github.com/Rigels94/career-exit-kit/blob/master/PRIVACY.md)

## 예시 프롬프트

- "다음 달에 퇴사해요. 지금까지 한 일을 경력기술서에 쓸 수 있게 정리하고 싶어요."
- "회사 메일로 가입해 둔 개인 계정들, 퇴사 전에 뭘 바꿔야 할까요?"
- "경력증명서는 퇴사하고 나서 언제까지 받을 수 있어요? 요청 메일도 써 주세요."
- "제가 만든 화면을 포트폴리오에 쓰고 싶은데, 회사에 허락받는 메일을 써 주세요."

## 설치

- Claude 앱·Cowork: Claude 디렉터리에서 설치하거나, 이 저장소를 zip으로 받아 플러그인 업로드(Add > Upload plugin)로 올립니다.
- Claude Code: `claude --plugin-dir <이 저장소 경로>`로 불러옵니다.

## 동작 시험 (evals)

`evals/`에는 정상 요청 4건과 거절해야 하는 요청 3건의 시험이 있습니다. `claude plugin eval <이 저장소 경로>`로 플러그인이 있을 때와 없을 때를 비교합니다. 시험 문장에 나오는 회사·사람 이름과 수치는 모두 가상입니다.

## 법령 안내에 대해

company-requests의 법령 내용은 2026-12-14에 확인한 일반 안내이며, 개인 상황에 대한 법률 자문이 아닙니다. 최신 조문은 국가법령정보센터(law.go.kr)에서 확인하세요.

## 문의

GitHub Issues: https://github.com/Rigels94/career-exit-kit/issues

## 라이선스

MIT
<!-- prettier-ignore-end -->
