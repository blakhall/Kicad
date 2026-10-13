# 게이트 드라이버 매칭 라이브러리 — 2026-10-04

2·4·6핀 Samtec SMM 단열 소켓을 DIP(THT)/SMD 각 3종 등록합니다. 기존 공용 심볼
`connectors:Conn_01x02`, `Conn_01x04`, `Conn_01x06`을 재사용하고 제조사·품번은
회로도 인스턴스에 입력합니다. 동일 도형을 구매 품번마다 복제하지 않았습니다.

| 핀 수 | DIP(THT) 풋프린트/품번 | SMD 풋프린트/품번 |
|---|---|---|
| 2 | SMM-102-01-L-S | SMM-102-02-L-S |
| 4 | SMM-104-01-L-S | SMM-104-02-L-S |
| 6 | SMM-106-01-L-S | SMM-106-02-L-S |

모든 풋프린트의 라이브러리 이름은 `connectors`입니다. 2.00mm 피치, 0.50mm TMM
수핀과 결합합니다. DIP 완성 홀 0.64mm, 동박 패드 1.25mm. SMD 권장 랜드
1.02×2.29mm, 두 랜드 행의 간격 3.048mm. `-LC` 옵션을 선택하지 않아 위치결정
홀은 없습니다. 1번 패드가 원점이며 모든 STEP 참조는 오프셋/회전 0, 배율 1입니다.
SMD의 소켓 삽입 축은 패드 원점에서 PCB Y=-1.524mm입니다.

공용 경로는 `${KICAD_GITHUB}/symbols/connectors.kicad_sym`,
`${KICAD_GITHUB}/footprints/connectors.pretty`,
`${KICAD_GITHUB}/3dmodels/connectors`입니다. 가격 Cost는 빈값으로 유지했습니다.
신규 자산의 사내 검색·기본 라이브러리 비교·제조사 CAD 정렬 근거는 검증 자료에 보존합니다.

## 통합 소켓 및 assembly

신규 심볼: `connectors:GateDriver_UCC21551_50x30_TMM_2_2_6`

풋프린트는 `connectors:GateDriver_UCC21551_50x30_TMM_2_2_6_THT`와
`connectors:GateDriver_UCC21551_50x30_TMM_2_2_6_SMD`입니다. HIGH 2핀(J1), LOW 2핀(J2), CONTROL 6핀(J3)을
하나로 묶었고, **현재 실제 50×30mm 게이트 보드를 수직 장착한 STEP**을 포함합니다.
원점은 J1_1 패드입니다. J2, J3의 첫 삽입 축 X 간격은 각각 14mm, 33mm입니다.
원점/핀번호/연결과 공용 3D 경로를 바꾸지 않고 회전하여 파워보드에 배치할 수 있습니다.

| 통합 패드 | 게이트 보드 신호 | X (mm, 삽입 축) |
|---|---|---|
| J1_1 | GH | 0 |
| J1_2 | KS_H | 2 |
| J2_1 | GL | 14 |
| J2_2 | KS_L | 16 |
| J3_1 | VIN12 | 33 |
| J3_2 | ehi | 35 |
| J3_3 | eli | 37 |
| J3_4 | PG_OK | 39 |
| J3_5 | GND_L | 41 |
| J3_6 | BIAS_EN | 43 |

CONTROL의 순서는 12V, PWM H(ehi), PWM L(eli), PG_OK, GND_L, BIAS_EN입니다.
PG_OK는 정상시 외부 3.3V 풀업으로 HIGH를 읽는 신호이며, 전원 차단/미장착 검출 신호로
단정하면 안 됩니다. GH/KS_H와 GL/KS_L는 각 MOSFET의 게이트/Kelvin source 쌍입니다.

| 조립 치수 | DIP(THT) | SMD |
|---|---:|---:|
| 소켓 삽입면 높이 | 3.556mm | 3.683mm |
| 게이트 보드 하단 높이 | 4.126mm | 4.253mm |
| 게이트 보드 상단 높이 | 34.126mm | 34.253mm |
| 수핀 삽입 길이(명목) | 3.20mm | 3.20mm |

이 치수는 파워보드 윗면 Z=0 기준입니다. DIP 관통 리드는 Z=-3.048mm까지 내려갑니다.
모듈 투영 courtyard 폭은 51mm이며 SMD 깊이는 약 8.84mm입니다.
STEP에서 게이트 보드와 소켓 플라스틱 간 겹침 체적은 6개 검사 모두 0mm³입니다.
가격과 조립 모듈 자체의 구매 품번/제조사는 미정입니다. 실물 공차·삽입/유지력 검증은
실제 샘플을 이용해 확인해야 하며, 현재 검사 결과는 CAD 정합 확인입니다.

통합 풋프린트는 세 소켓의 기계적 배치를 묶은 설계 자산입니다. 단일 구매 커넥터가
아닙니다. 자동 위치 파일에서는 제외했고, 실장 발주에는
`catalogs/samtec_smm_mating_20261004.json`의 module_variants 항목을 펼쳐
SMM-102 두 개 + SMM-106 한 개 + 게이트 보드 한 개로 관리합니다.

## 사용 및 검증

예제 프로젝트 `Mating_Connector_Demo`에는 6개 개별 소켓과 2개 통합 assembly가
있습니다. 예제의 모든 핀은 NC로 표시했으며, **파워보드의 실제 배선 설계는 아닙니다**.
핀을 사용하는 프로젝트에서는 NC를 제거하고 해당 신호를 연결하십시오.
Manufacturer/PartNumber/Cost 등의 속성은 해당 회로도 인스턴스를 기준으로 BOM에
내보내며 공용 라이브러리 업데이트로 인스턴스 값을 덮어쓰지 않습니다.
다른 PC에서는 KICAD_GITHUB를 공용 저장소 경로로 설정하고, 제공한 두 lib-table을
사용하거나 connectors 카테고리를 등록하십시오.

검증 명령: KiCad CLI 10.0.6 --version; 실제 게이트 회로 sch export netlist(80부품);
예제 sch export netlist/erc/pdf/svg; pcb drc --schematic-parity; 개별 fp export svg;
pcb render(top/angled/bottom/rear); kicad_toolkit validate 및 connectors 카테고리 audit.
검증 건수와 공용의 기존 미해결 사항은 validation.json/shared_audit_after.json에 기록합니다.
게이트 보드 원본의 회로·PCB 배선·배치는 변경하지 않았습니다.

3D 출처는 SMM 제조사 STEP 6개를 좌표만 정렬한 것과 현재 게이트 PCB의 실제 STEP
내보내기입니다. 제조사 CAD는 1.99898mm 피치로 표현되어 명목 2mm 랜드와 최대
0.0051mm 차이가 있으며 접점이 해당 랜드 안에 들어가는 것을 검사했습니다.
기본 KiCad 소켓은 THT 높이 5.60mm / SMD 높이 4.25mm, SMD 랜드 0.9×2mm 등으로
SMM 도면과 달라 채택하지 않았습니다. 공용의 기존 TMM/CLP/DSP socket pair는
각각 수핀/1.27mm 이열/다른 모듈 치수이므로 SMM 자산으로 재사용하지 않았습니다.

제조사 자료: [SMM 제품](https://www.samtec.com/products/smm),
[단열 도면](https://suddendocs.samtec.com/prints/smm-1xx-xx-xx-s-xx-xx-x-xx-mkt.pdf),
[THT 권장 랜드](https://suddendocs.samtec.com/prints/smm-th-s.pdf),
[SMD 권장 랜드](https://suddendocs.samtec.com/prints/smm-s.pdf).
Samtec/CADENAS 원본 모델과 내려받은 이용 안내문은 제작 증거에 보존했습니다.
