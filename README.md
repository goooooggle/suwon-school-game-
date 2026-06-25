# 수원초 게임 - GitHub Pages 고속 로딩 버전

이 폴더는 GitHub Pages에 올리기 쉽게 정리한 버전입니다.

## 구성

- `index.html` : 게임 실행 파일
- `assets/images/` : 이미지 파일
- `assets/audio/` : BGM, 효과음 파일
- `.nojekyll` : GitHub Pages용 설정
- `최적화_보고서.txt` : 파일 크기 및 변환 내역

## 기존 버전과 차이

기존 버전은 이미지와 음악이 모두 `index.html` 안에 들어 있어서 HTML 하나가 약 40MB였습니다.

이 버전은 이미지와 음악을 `assets` 폴더로 분리했습니다.

효과:
- 첫 화면이 더 빨리 뜸
- 로딩중 화면 표시
- 첫 화면에 필요한 이미지만 먼저 로딩
- 나머지 이미지는 게임 진행 전후에 뒤에서 로딩

## GitHub Pages 업로드 방법

1. 이 ZIP 파일의 압축을 풉니다.
2. GitHub Desktop에서 새 repository를 만듭니다.
3. 압축 푼 폴더 안의 파일 전체를 repository 폴더에 넣습니다.
   - `index.html`
   - `assets` 폴더
   - `.nojekyll`
   - `README.md`
   - `최적화_보고서.txt`
4. GitHub Desktop에서 commit 합니다.
5. Publish repository를 누릅니다.
6. GitHub 웹사이트에서 해당 repository로 들어갑니다.
7. Settings → Pages로 이동합니다.
8. Source: Deploy from a branch
9. Branch: main / root 선택
10. Save

완료 후 주소는 보통 아래 형태입니다.

`https://깃허브아이디.github.io/저장소이름/`

이 주소로 QR코드를 만들면 됩니다.

## 주의

- 모바일 브라우저 정책 때문에 음악은 첫 터치 이후 재생됩니다.
- GitHub Pages 반영에는 몇 분 걸릴 수 있습니다.
- 파일을 수정해서 다시 올리면 새로고침해도 캐시가 남을 수 있으니, 휴대폰에서 강력 새로고침하거나 잠시 기다리면 됩니다.
