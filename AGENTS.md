# Obang Saju — AI 협업 안내
이 저장소는 Muse, Gemini, Claude 등 어떤 AI로든 수정·디자인할 수 있게 열어둔 프로젝트입니다.
## 프로젝트
- Obang: 영어권 K-드라마 팬 대상 한국 사주 궁합 사이트. 브랜드 표기 `Obang — Korean Saju, designed in Korea`
- `index.html` 단일 파일 정적 사이트 (빌드 없음). `README.md`에 이메일 게이트 모델과 TODO.
## 디자인 원칙 (한국 전통)
- 한지 배경, 오방색, 단청 테두리, 붉은 도장, 명조 제목, 넉넉한 여백
- 중국풍 용·등롱, 일본풍 벚꽃·토리이 혼용 금지. 가짜 한자 금지
## 계산 원칙
- 년·월·일 3주 기준, 일간만 보여주지 말 것. 숫자 궁합 점수 금지 (Strong/Growing match 단계)
- 월주 절기 근사, 3주 한계, entertainment 고지를 지우지 말 것
- 정식 엔진 후보: npm `manseryeok`(yhj1024, MIT), `@fullstackfamily/manseryeok`(urstory, MIT). 진태양시 보정 정책은 제품 결정 후 고정·공개
## 수정 규칙
- 모든 카드는 생년월일 입력 즉시 카드 형식으로 전부 공개. 단, 마지막 카드(올해 운세)만 블러 처리하고 이메일 입력 후 공개. 그 외 섹션별 잠금·크레딧 도입 금지
- 이메일 서버 연결 전에는 "이메일은 이 브라우저(localStorage)에만 저장되고 서버로 전송·저장되지 않는다" 고지 유지
