# HANDOFF

## 현재 상태 (2026-11-28)
- 엑셀 계산기 `산출세액계산기.xlsx` 완성: INDEX/MATCH로 세율·누진공제 조회, ROUNDDOWN으로 원 미만 버림. 기준값 시트에는 기본세율표만 남김.
- 웹 계산기 `index.html` 완성: 엑셀과 같은 결과(14,000,001 → 840,000원, 123,456,789 → 27,769,876원 등) 확인.
- GitHub: https://github.com/cho-kyeongseon/income-tax-calculator (main)
- Vercel 프로젝트 income-tax-calculator 연결 완료. main에 푸시하면 자동 배포된다.
- 엑셀 파일 이름은 `종합소득세 산출세액계산기.xlsx` (index.html 다운로드 링크도 이 이름).

## 다음에 할 일
- 세법 개정 시 세율표 갱신(엑셀과 index.html 둘 다).
