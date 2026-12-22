# GGPLI

여러 사람이 한 로비에서 움직이고 대화하는 웹 게임의 프론트엔드입니다. https://ggpli.com

Next.js, React, TypeScript, TanStack Query로 만들었고 Vitest와 Playwright로 검사합니다. 실시간 서버는 NestJS로 만든 별도 저장소에 있습니다.

## 실시간 로비

처음에는 150ms마다 위치를 물어봤고, 지금은 WebSocket으로 바뀐 것만 보냅니다. 사람이 몰리면 가까운 30명까지만 받습니다.

남의 움직임은 받은 위치를 잠깐 모았다가 이어서 그립니다. 연결이 끊기면 간격을 늘려 가며 다시 붙습니다.

부하 시험 방법과 결과, 남은 한계는 [docs/LOBBY-REALTIME.md](docs/LOBBY-REALTIME.md)에 적었습니다.

## 실행

```bash
pnpm install
cp .env.example .env.local
pnpm dev
```

## 검사

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm e2e
```

PR을 올리면 타입 검사, lint, 단위·화면 테스트, 프로덕션 빌드를 GitHub Actions가 확인합니다.

## 폴더

| 경로 | 내용 |
| --- | --- |
| `app/` | 화면과 라우트. 로비는 `app/_lobby` |
| `lib/` | 로비 연결과 보간, 공통 코드 |
| `docs/` | 설계와 측정 기록 |
| `e2e/` | Playwright 테스트 |
