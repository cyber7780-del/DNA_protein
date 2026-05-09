# DNA_protein
 DNA 서열을 보고, 서열의 유전적 변이가 단백질의 구조적/기능적 변화(phenotype)로 이어지는 과정을 분석하는프로그램(웹 형식으로 쓰기 쉽게)을 만들어줘
분석 파이프라인
   1.  염기 서열 번역
   2.  변이 지점 식별
   3. 물리화학적 특성 분석 (bio-python을 사용해 단백질의 분자량, 등전점, 불안정 지수, 지방족
   지수, 친수성 지수 등을 계산)
   4. 기능적 영향 예측 (meta AI의 ESM-2 언어 모델을 사용해 치명적인 정도를 예측해줘)
      🧬 DNA-to-Phenotype 분석 리포트 (예시)

  1. 입력 서열 요약
   * Reference (정상): ATG GTG CAC CTG ACT CCT GAG GAG... (Hemoglobin Beta)
   * Variant (변이): ATG GTG CAC CTG ACT CCT GTG GAG... (A → T 치환)

  2. 변이 분석 결과
   * Mutation Type: SNP (Single Nucleotide Polymorphism)
   * Genomic Change: c.20A>T
   * Protein Change: p.Glu7Val (p.E7V)
   * Variant Effect: Missense Mutation

  3. 물리화학적 특성 분석 (Biopython)
  정상 단백질(Ref)과 변이 단백질(Var)의 생화학적 수치 비교 결과입니다.

  ┌────────────────┬─────────────────┬───────────────┬────────────────────┐
  │ 분석 항목      │ Reference (Glu) │ Variant (Val) │ 변화 정도          │
  ├────────────────┼─────────────────┼───────────────┼────────────────────┤
  │ 분자량 (MW)    │ 15,867.2 Da     │ 15,837.2 Da   │ -30.0 Da           │
  │ 등전점 (pI)    │ 6.87            │ 6.95          │ +0.08              │
  │ 불안정 지수    │ 35.2 (Stable)   │ 36.1 (Stable) │ +0.9               │
  │ 지방족 지수    │ 82.5            │ 85.1          │ +2.6               │
  │ 친수성 (GRAVY) │ -0.450          │ -0.380        │ +0.070 (수치 증가) │
  └────────────────┴─────────────────┴───────────────┴────────────────────┘

  > 분석 의견: 7번 위치의 음전하를 띠는 친수성 아미노산(Glu)이 무전하의 소수성
  아미노산(Val)으로 교체되었습니다. 이는 단백질 표면의 소수성을 증가시켜 비정상적인 응집을
  유발할 가능성이 큽니다.

  4. 기능적 영향 예측 (Meta ESM-2 AI)
  ESM-2 언어 모델이 분석한 변이의 치명도 점수입니다.

   * ESM-2 Score (Log-Likelihood Ratio): -9.45
   * Predicted Impact: 🔴 High / Pathogenic
   * 신뢰도: 94%

  > AI 판독: 해당 위치의 Val 치환은 진화적으로 매우 드물며, 단백질의 구조적 안정성을
  심각하게 저해할 것으로 예측됩니다. (치명적 변이 가능성 높음)

  ---

  🖥️ 웹 UI 구성 (Streamlit 시각화 예시)
   * Sequence Viewer: 정상과 변이 서열의 차이점을 색상으로 강조하여 표시.
   * Property Charts: 등전점, 친수성 등의 변화를 막대 그래프로 시각화.
   * ESM-2 Heatmap: 해당 위치에서 다른 아미노산으로 바뀔 경우의 위험도를 히트맵으로 제시.
         
