# culture-files

공공데이터포털에서 **문화 분야 파일데이터**(도서관·박물관·공연·축제·관광·국가유산·체육·평생학습 등)를 매일 모읍니다.

- 무엇이 있는지: [`data/index.json`](data/index.json), 수집 상태: [`data/_state.csv`](data/_state.csv)
- 자료마다 `data/<목록번호>/`: `latest.csv.gz`(정리본, 전화·좌표 칸 제외), `by_sigungu.csv`(시군구 개수), `meta.json`(원천·수집일·이용조건)
- 원본: Releases `files-날짜`

원천: [공공데이터포털](https://www.data.go.kr). 이용조건은 자료마다 `meta.json`의 "이용조건"을 따릅니다. 수집: [gov-lib-data](https://github.com/altarry-prog/gov-lib-data) `file-bulk` 워크플로.
