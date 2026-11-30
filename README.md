# GDGhost Web

GDGoC SMU 부원 커뮤니티 **GDGhost**의 프론트엔드입니다. 서비스 소개와 화면은 [조직 페이지](https://github.com/Perfourmance)에 있습니다.

| 항목 | 내용 |
| --- | --- |
| 스택 | React 19 · TypeScript · Vite · Tailwind CSS 4 · TanStack Query · React Router · PWA |
| 디자인 | 비회원은 낮, 로그인한 부원은 밤의 동화 마을. 유령 캐릭터 7가지 자세 |
| 상태 | 기능 전부 연결 · 시연 배포 후 종료 |

## 화면 구성

| 구역 | 화면 |
| --- | --- |
| 일반 앱 `/` | 홈 · 질문 · 부원 · 선배 찾기 · 일정 · 모집 · 이벤트 · 공유 · 피드 · 공지 · 알림 · 검색 · 설정 · 커피챗 |
| 가입 · 계정 | 회원가입 7단계 · 알림 준비 · 로그인 · 아이디 찾기 · 비밀번호 재설정 · 이메일 변경 확인 |
| 운영 `/ops` | 운영 홈 · 공지 · 이벤트 · 인증 확인 · 신고 · 라우팅 현황 · 부원 관리 · 졸업 · 초대 코드 |
| 어드민 `/smugoc_admin` | 에러 · 배치 · AI 로그 · 라우팅 CSV · 계정 도구 |

## 구현에서 신경 쓴 것

- **같은 출처로 API 호출** — 항상 상대 경로 `/api`. 개발은 Vite 프록시, 배포는 Cloudflare Worker가 백엔드로 넘겨 쿠키 · CSRF를 그대로 씀
- **서버 상태는 TanStack Query** — 캐시 · 다시 불러오기 · 낙관적 갱신(좋아요 · 저장)
- **중복 제출 방지** — 작성 화면을 열 때 `Idempotency-Key`를 만들어 재시도에도 같은 값
- **사진** — 올리기 전에 캔버스로 다시 그려 크기를 줄이고 EXIF(위치 정보)를 지운 뒤 R2에 직접 업로드
- **PWA · 웹 푸시** — 홈 화면에 추가, 서비스 워커가 푸시를 받아 해당 글로 이동
- **접근성** — 휴대폰의 '동작 줄이기'가 켜져 있으면 전환 효과 없이 이동

## 폴더

```
src
├── pages        주소별 화면
├── features     기능별 API 호출 · 훅 · 부품 (questions, shares, ops …)
├── components   공통 부품 · 동화 마을 테마(story)
├── lib · hooks  API 클라이언트 · 공통 함수
├── styles       테마 CSS
└── sw.ts        서비스 워커 (푸시)
worker/index.js  Cloudflare Worker — 정적 화면 + /api 전달
```

## 실행

```bash
npm install
npm run dev       # http://localhost:3000 — 백엔드(gdghost-server)를 8080에 띄워 두면 /api가 연결됩니다
npm run build     # 타입 검사 + 빌드
npm run lint
```

## 배포

`wrangler.jsonc` + `worker/index.js`로 Cloudflare Workers에 올립니다. `dist`를 정적으로 내보내고 `/api/*`만 백엔드로 넘깁니다(백엔드 주소는 `worker/index.js`의 `BACKEND`). 시연 배포는 내린 상태입니다.

글꼴: 카페24 써라운드 · 나눔스퀘어라운드 (`src/assets/fonts/LICENSE.md`)
