# ETIGRAM 웹사이트

피그마 프로토타입을 옮긴 정적 웹사이트입니다. 빌드 과정 없이 이 폴더를 그대로 올리면 동작합니다.

## 구성

- `index.html`: 화면, 스타일, 스크립트, 72개 픽토그램 문구 전체
- `assets/`: 웹용으로 줄인 이미지 186개 (약 3.8MB)

폰트는 Pretendard Variable을 jsDelivr CDN에서 불러옵니다.

## 주소

| 화면 | 주소 |
| --- | --- |
| 메인 | `#/` |
| About | `#/about` |
| Guidelines 1, 2 | `#/guidelines`, `#/guidelines/2` |
| 카테고리 상세 | `#/category/a/1` ~ `#/category/h/9` |

## 이미지와 원본의 대응

원본 8192px PNG를 줄여 넣었습니다. 이미지를 바꿀 때는 같은 파일명으로 덮어쓰면 됩니다.

| 사이트 파일 | 크기 | 원본 |
| --- | --- | --- |
| `assets/pictograms/A-01.png` ~ `H-09.png` (72개) | 1200px | `n-m Grid X.png` (A=1 ... H=8) |
| `assets/process/A-01-1.png` 등 (108개) | 500px | `n-m-process-1~3.png` |
| `assets/guidelines/format-a.png` | 800px | `3-3 Grid O.png` |
| `assets/guidelines/format-b.png` | 800px | `1-7 Grid O.png` |
| `assets/guidelines/format-c.png` | 800px | `4-7 Grid O.png` |
| `assets/guidelines/grid.png` | 1400px | `1-1 Grid O 15%.png` |
| `assets/about/picture-gram.jpg` | 2400px | 상형문자 사진 |
| `assets/about/etigram.jpg` | 2400px | 도로 사진 |
| `assets/video/intro.mp4` | 740×892 | `Comp_1.mp4` (1920×1080)을 피그마 크롭 영역대로 자름 |
| `assets/video/intro-poster.jpg` | 740×892 | 영상 2초 장면 (영상이 안 뜰 때 대신 표시) |
| `assets/video/logo-motion.mp4` | 650×230 | `에티그램_로고_모션.mp4`에서 로고 영역만 자름 (원본 x 640~1290, y 440~670) |
| `assets/video/logo-motion-poster.jpg` | 650×230 | 로고가 완성된 4.5초 장면 |

로고 모션은 메인과 카테고리 화면 오른쪽 위에 Figma `Frame 15`와 같은 위치로 들어가고, 반복 재생됩니다.

메인 영상은 소리 없이 자동 재생되고 반복됩니다. 메인을 벗어나면 멈췄다가 돌아오면 이어서 재생됩니다. 영상을 바꿀 때는 같은 크기(586:707 비율)로 잘라 `intro.mp4`를 덮어쓰세요.

폴더 번호와 다르게 연결한 제작 과정 2세트:

| 사이트 | 원본 파일 | 이유 |
| --- | --- | --- |
| E-05 | `5-4-process` | 스케치가 눈 모양이고, 피그마에서 제작 과정이 있는 항목이 E-05 |
| F-03 | `6-6-process` | 스케치가 스피커와 십자가 모양이고, 피그마에서 제작 과정이 있는 항목이 F-03 |

## 배포

Netlify, Vercel, Cloudflare Pages, GitHub Pages 같은 정적 호스팅에 이 폴더를 올리고, 해당 서비스 설정에서 구입한 도메인을 연결하면 됩니다. 주소에 `#`을 쓰는 방식이라 별도의 서버 설정은 필요 없습니다.

공유 이미지(`og:image`)와 파비콘은 아직 넣지 않았습니다. 도메인이 정해지면 `index.html`의 `<head>`에 추가하세요.
