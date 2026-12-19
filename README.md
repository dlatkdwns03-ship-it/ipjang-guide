# 입장거봉포도휴게소 종합안내도

휴게소 종합안내도를 휴대폰에서 볼 수 있게 만든 웹페이지입니다. 현장에 붙인 QR코드가 이 주소로 연결됩니다.

- 주소: https://dlatkdwns03-ship-it.github.io/ipjang-guide/
- 이 저장소의 이름을 바꾸거나 지우면, 또는 비공개로 돌리면 QR코드가 열리지 않습니다.

## 파일

- `index.html` 안내도 페이지. 지도와 시설 목록이 들어 있습니다. 시설 이름을 고치려면 이 파일에서 해당 이름을 찾아 바꿉니다(지도 표지 설명과 목록, 두 곳).
- `stores.json` 매장 메뉴와 고객의 소리 설정.
- `img/매장번호/` 매장 사진과 메뉴 사진.

## 매장 메뉴 넣는 법

`stores.json`의 `stores`에 매장 번호로 넣습니다. 내용이 있는 매장만 목록에 "메뉴" 표시가 붙고, 누르면 매장 사진과 판매 메뉴가 열립니다.

```json
{
  "feedback": { "form": "" },
  "stores": {
    "25": {
      "photo": "img/25/store.jpg",
      "note": "안내 문구",
      "items": [
        { "name": "메뉴 이름", "price": "0,000원", "photo": "img/25/01.jpg" }
      ]
    }
  }
}
```

- `photo`, `note`, `price`는 없어도 됩니다. 메뉴 사진이 하나도 없으면 이름과 가격만 한 줄씩 나옵니다.
- 사진은 올리기 전에 줄입니다. 매장 사진은 가로 1200px, 메뉴 사진은 정사각형 600px, JPEG.
- 메뉴 이름은 검색에도 잡힙니다.

## 고객의 소리

`feedback.form`에 설문지 주소(Google 설문지라면 `.../viewform?embedded=true`)를 넣으면 "고객의 소리" 단추가 나타나고, 누르면 페이지 안에서 설문지가 열립니다. 새 창으로만 열려면 `feedback.link`에 주소를 넣습니다.

## 올리는 법

사이트는 `gh-pages` 가지에서 나갑니다. 고친 뒤에는 `main`과 `gh-pages`에 같이 올립니다.

    git push origin main main:gh-pages

제목 글꼴은 도현체(Do Hyeon, SIL Open Font License 1.1)에서 이 페이지에 나오는 글자만 담았습니다. 없는 글자는 기본 글꼴로 보입니다.
