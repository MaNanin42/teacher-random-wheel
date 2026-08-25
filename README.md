# 오늘의 랜덤박스

교사가 수업 중 바로 사용할 수 있는 정적 웹 추첨 도구입니다. 서버나 빌드 과정 없이 GitHub Pages에 배포할 수 있습니다.

## 기능

- 1명 뽑기, 여러 명 뽑기, 전체 순서, 모둠 만들기
- 1명 뽑기에서는 같은 항목을 여러 번 입력해 추첨 확률 조정
- 기본 1~35번, 직접 명단 수정(2~50명)
- 당첨자 제외 및 복구
- 브라우저 보안 난수 기반 추첨
- 성격이 다른 3종 효과음(아케이드·드럼·벨), 애니메이션, 전체화면, 결과 복사
- 명단 전체 삭제 후 5초 안에 실행 취소
- 입력 명단과 설정을 현재 브라우저에 저장

## 실행

`index.html`을 열거나 이 폴더에서 정적 웹 서버를 실행합니다.

## GitHub Pages 배포

1. 새 저장소 이름을 `teacher-random-wheel`로 만듭니다.
2. 이 폴더의 파일을 저장소 최상위에 올립니다.
3. **Settings → Pages → Deploy from a branch**에서 배포 브랜치의 `/root`를 선택합니다.

외부 라이브러리와 빌드 과정은 필요하지 않습니다.

## 폴더 구조

```text
teacher-random-wheel/
├─ .gitignore
├─ index.html
├─ README.md
└─ assets/
   ├─ css/
   │  └─ style.css
   └─ js/
      └─ app.js
```

- `index.html`: GitHub Pages 진입점과 화면 구조
- `assets/css/style.css`: 반응형 화면 스타일
- `assets/js/app.js`: 추첨·저장·효과음·접근성 동작
