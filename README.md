# 하루 한장, 역설의 가르침 365

매일 하루 한 장의 명언을 전하는 웹앱입니다. 1월 1일부터 12월 31일까지 365일의 고정 명언을 담고 있으며, 책읽기·랜덤·전체 목록·보관함·단상 기록 기능을 제공합니다.

## 공개 웹사이트 (GitHub Pages)

https://songminkyeong365.github.io/JUNGBUB365_APP/

## 개발

```bash
npm install
npm run dev      # 로컬 개발 서버
npm run build    # dist/ 프로덕션 빌드
```

## 배포

- `main` 브랜치: 앱 소스 코드
- `gh-pages` 브랜치: `npm run build`로 생성한 `dist/` 산출물 (GitHub Pages가 이 브랜치의 루트에서 서비스)
- Vite 설정의 `base: './'` 덕분에 `/JUNGBUB365_APP/` 같은 하위 경로에서도 자산이 정상 로드됩니다.
