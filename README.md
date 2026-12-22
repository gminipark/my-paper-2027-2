# Visual-WSD

## 디렉토리 구조

- `references/` — 참고 논문 PDF 및 OpenReview 자료 (Git 추적)
- `data/WSD-ViG/` — WSD-ViG 데이터셋 (`*.zip`, CSV 샘플; 대용량이라 `.gitignore`로 제외)
- `notes/` — 문헌 분석, 실험 계획, 결과 정리
- `paper/` — 논문 본문(LaTeX) 및 참고문헌
- `figures/` — 실험 그래프 및 시각화 자료
- `scripts/` — 실험/분석/시각화 스크립트

## 원본 공유 폴더 동기화

원본 경로: `\\163.180.175.31\gmpark\논문\WSD`

```powershell
# 논문 PDF 동기화
robocopy '\\163.180.175.31\gmpark\논문\WSD' 'D:\논문\Visual-WSD\references' '*.pdf' /COPY:DAT /R:2 /W:3

# 데이터셋 동기화 (Git 제외)
robocopy '\\163.180.175.31\gmpark\논문\WSD\WSD-ViG' 'D:\논문\Visual-WSD\data\WSD-ViG' /E /XO /COPY:DAT /R:2 /W:3
```
