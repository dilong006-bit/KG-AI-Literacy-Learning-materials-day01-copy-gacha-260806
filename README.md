# 🎰 Copy Gacha

**검증된 6가지 공식으로 마케팅 카피를 뽑고, 추적하고, 학습하는 서버리스 웹앱**

제품 키워드 하나만 넣으면 검증된 카피라이팅 프레임워크 기반 헤드라인 6종을 즉시 생성합니다.
모든 결과는 입력 맥락과 함께 이력으로 남고, 사용자의 반응을 학습해 선호 스타일을 추천합니다.

> 서버·DB·외부 API 없이 100% 브라우저에서 동작합니다. (모든 데이터는 사용자 기기에만 저장)

---

## ✨ 주요 기능

### 카피 생성 (v1.0)
- **6가지 검증 공식** — 숫자형(4U) · 질문형(AIDA) · 혜택형(FAB) · 공포소구형(PAS) · 호기심형(Curiosity Gap) · 트렌드형(4C)
- **한국어 조사 자동 처리** — 받침을 계산해 `을/를`, `이/가`, `로/으로` 등을 정확히 부착
- **톤앤매너 4종** — 전문적 · 친근한 · 재미있는 · 긴급
- **룰렛(가챠) 애니메이션** — 6장의 카드가 슬롯머신처럼 돌다가 순차적으로 멈춤
- **복사 / 즐겨찾기 / 같은 공식 다시 생성**, 공식 설명 팝오버

### 워크스페이스 고도화 (v2.0)
- **F10 · 생성 이력** — 모든 결과를 입력 메타(키워드·타깃·혜택·톤)와 함께 IndexedDB에 자동 저장. 검색 · 필터 · **동일조건 재생성** · **입력 불러오기** · 삭제
- **F11 · 리액션 & 코멘트** — 👍❤️🔥🤔 리액션과 200자 메모를 카피별로 부착
- **F12 · 인기 스타일 학습** — 복사·즐겨찾기·리액션 신호를 규칙 기반으로 집계(StyleScore)해 선호 공식을 상단 정렬 + `🔥 인기` 배지 (ML 아님, 로컬 통계)
- **F13 · KPI 대시보드** — 총생성·채택률·평균 품질점수, 공식별/톤별 분포, 리액션 구성, 품질 추이
- **F14 · 카피 엔진 v2** — 파워워드·감정 트리거, **품질 스코어링(0~100)**, 클리셰 블랙리스트, 60점 미만 자동 재생성

---

## 🛠 기술 스택

| 구분 | 내용 |
|------|------|
| Framework | React 18 |
| Build Tool | Vite 5 |
| Styling | Vanilla CSS (디자인 토큰 기반) |
| Storage | IndexedDB (LocalStorage 폴백) |
| Utilities | clsx |

---

## 📁 프로젝트 구조

```
src/
├── components/
│   ├── InputForm.jsx        # 키워드·톤 입력 폼
│   ├── ResultsGrid.jsx      # 결과 그리드 (인기순 정렬)
│   ├── HeadlineCard.jsx     # 카피 카드 (품질·리액션·코멘트)
│   ├── RouletteReel.jsx     # 가챠 애니메이션
│   ├── ReactionBar.jsx      # 리액션 버튼 (F11)
│   ├── FavoritesSection.jsx # 즐겨찾기
│   ├── HistoryPanel.jsx     # 생성 이력 (F10)
│   ├── Dashboard.jsx        # KPI 대시보드 (F13)
│   └── Tabs.jsx             # 생성 / 이력 / 지표 탭
├── hooks/
│   ├── useHeadlineGenerator.js  # 생성 흐름·룰렛
│   └── useHistory.js            # 이력 단일 소스 (IndexedDB)
├── utils/
│   ├── generator.js   # 카피 엔진 v2 (톤·품질 게이트)
│   ├── quality.js     # 품질 스코어링 (F14)
│   ├── josa.js        # 한국어 조사 자동 선택
│   ├── stats.js       # 인기 학습·KPI 집계 (F12/F13)
│   ├── db.js          # IndexedDB 래퍼 + 폴백
│   ├── clipboard.js   # 클립보드 복사
│   └── validation.js  # 입력 검증
├── data/
│   ├── formulas.js    # 6가지 공식 + 프레임워크
│   └── lexicon.js     # 파워워드·트리거·톤·클리셰
├── styles/            # 컴포넌트별 CSS
├── App.jsx
└── main.jsx
```

---

## 🚀 실행 방법

```bash
# 의존성 설치
npm install

# 개발 서버 (http://localhost:5173)
npm run dev

# 프로덕션 빌드
npm run build

# 빌드 미리보기
npm run preview
```

> Node.js 18+ 필요.

---

## 🏗 아키텍처 노트

- **이력이 단일 소스(Single Source of Truth)** — `GenerationEntry`가 헤드라인 + 입력 메타 + 피드백(즐겨찾기·리액션·코멘트·복사수)을 모두 보유합니다. 즐겨찾기·현재 결과는 이력의 파생 뷰입니다.
- **저장소 추상화** — IndexedDB를 기본으로 하고, 미지원/차단(사생활 보호 모드) 시 LocalStorage로 자동 폴백합니다.
- **"학습" = 규칙 기반 통계** — 머신러닝이 아니라 로컬 행동 신호의 가중 집계로 선호 스타일을 도출합니다. 모든 데이터는 기기에만 저장되고 외부로 전송되지 않습니다.
- v1.0 즐겨찾기(LocalStorage) 데이터는 최초 실행 시 v2 이력 스키마로 1회 자동 마이그레이션됩니다.

---

## 📌 문서

- 기획: `ref/day01-final_project_PRD.md` (v1.0), `ref/day01-final_project_PRD_upgrade-01.md` (v2.0)

---

_KG AI Literacy 학습 프로젝트 · Day 01_
