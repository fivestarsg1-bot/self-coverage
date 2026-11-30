# 내 보장 확인하기 (1단계)

GitHub Pages에 이 폴더 그대로 올리면 동작합니다. 서버·API 없음, PDF는 브라우저 안에서만 처리.

- `index.html` 화면과 로직. 팀 기준은 상단 `CONFIG.std`(만원), 상담 버튼 링크는 `CONFIG.contactUrl`.
- `vendor/pdfjs` PDF.js 4.4.168 (워커 파일의 ESC 문자 1개를 `\x1b`로 바꿈, 동작 동일)
- `vendor/tesseract` tesseract.js 5.1.1 + 한국어 데이터(best_int). `worker.min.js`는 언어 데이터를 직접 넘길 때의 버그(t.data→t.code) 한 곳을 고침.
  언어 데이터는 `.gz.wasm` 이름으로 둠(정적 호스팅에서 바이너리로 받기 위함).

보장분석표 PDF는 글자가 아닌 이미지라서, 표의 선을 찾아 칸을 잘라 숫자만 글자인식합니다.
53줄이 양식 그대로면 순서로 매칭, 다르면 담보 이름을 읽어 매칭합니다.
