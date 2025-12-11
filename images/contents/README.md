# Contents 프로젝트 이미지 폴더

이 폴더에 Contents 프로젝트의 썸네일 이미지를 넣어주세요.

## 파일 이름 규칙

현재 코드에서 사용하는 이미지 파일명:
- `A1.jpg` - 무리 (群れ)
- `A2.jpg` - AESTURA 365
- `B1.jpg` - 그냥 해!
- `B2.jpg` - 옥수수와 나
- `C1.jpg` - DAMNMONKEE
- `C2.jpg` - PINK SLIME

## 이미지 형식

- 권장 형식: JPG, PNG, WebP
- 권장 크기: 190x260px (또는 비슷한 비율)
- 이미지가 없으면 자동으로 숨겨지고 텍스트만 표시됩니다.

## 이미지 경로 변경

`index.html` 파일의 `contentsProjects` 배열에서 각 프로젝트의 `image` 필드를 수정하면 됩니다.

예:
```javascript
{ code: 'A1', name: '무리 (群れ)', image: 'images/contents/muri.jpg', ... }
```


