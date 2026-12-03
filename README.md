# apt_sales — 서울 아파트 매매 실거래

국토교통부 실거래가 공개시스템에서 내려받은 CSV를 그대로 `data/` 폴더에 두고,
`index.html`이 브라우저에서 직접 읽어 보여줍니다.

## 데이터 추가·갱신
1. 국토부에서 받은 CSV를 **수정하지 않고** `data/연도.csv` 이름으로 저장 (예: `data/2027.csv`)
2. 새 연도라면 `index.html`의 `YEARS` 목록에 연도 추가
3. 커밋·푸시하면 끝

## 실행
- GitHub Pages: Settings → Pages → Branch `main` / `(root)` → https://urbansciencedata-beep.github.io/apt_sales/
- 내 컴퓨터: `python3 -m http.server` 후 http://localhost:8000
  (index.html을 더블클릭해 열면 브라우저 보안 때문에 CSV를 읽지 못합니다)
