# 교대 휴식 플래너

장거리 비행 조종사 In-flight rest(교대 휴식) 계획 도구. `index.html` 한 파일로 동작합니다.

- 편조: 4명 2 SET Multiple Break(Equal, SSLL, LLSS, LSSL, SLLS), 4명 Quick Turn, 3명 Multiple / Single / Quick Turn, 5명 Multiple Break
- T/O(UTC)와 Flight Time 입력 → 근무·휴식 차트, WOCL(KST 02–06, 14–18) 표시, UTC/KST/현지 시각 표
- 차트 경계를 끌어 5분 단위 수동 조정(각자의 총 휴식·근무는 균등하게 유지), 되돌리기, 브리핑용 텍스트 복사

계산 기준은 FCRM 1.24.5–1.24.6 권장 패턴이며, 5명 패턴은 별도로 정한 규칙(1인당 근무 FT×2/5 균등)입니다. 실제 적용은 해당 편 PIC가 결정합니다.
