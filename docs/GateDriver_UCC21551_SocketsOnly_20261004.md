# 게이트 드라이버 소켓만 표시하는 통합 풋프린트

기존 게이트 보드 포함 조립형과 별도로 아래 3개 소켓만 있는 버전을 추가했습니다.

| 형태 | 공용 풋프린트 |
|---|---|
| DIP/THT | connectors:GateDriver_UCC21551_50x30_TMM_2_2_6_SocketsOnly_THT |
| SMD | connectors:GateDriver_UCC21551_50x30_TMM_2_2_6_SocketsOnly_SMD |

회로도 심볼은 기존 `connectors:GateDriver_UCC21551_50x30_TMM_2_2_6`를 공유합니다. 배치한 심볼의
Footprint 필드에서 위 이름을 선택하십시오. PartNumber·Manufacturer·Cost 등은
해당 인스턴스에 보존하며 묶음 자체의 제조사·구매 품번·가격은 빈 값입니다.
실장 BOM은 catalog의 socket_only_variants를 펼쳐 J1 SMM-102, J2 SMM-102,
J3 SMM-106 세 개로 관리합니다. 게이트 보드는 이 버전 BOM에 포함하지 않습니다.

HIGH(J1) → LOW(J2) → CONTROL(J3) 순서, 첫 삽입축 X=0/14/33mm,
10개 패드 이름·좌표·치수·드릴·원점은 기존 조립형과 동일합니다.
J1_1=GH, J1_2=KS_H, J2_1=GL, J2_2=KS_L,
J3_1..6=12V/ehi/eli/PG_OK/GND_L/BIAS_EN입니다.

소켓 높이는 THT 3.556mm, SMD 3.683mm입니다. THT 관통 리드는 -3.048mm까지
내려갑니다. 3D는 기존 제조사 STEP의 소켓 3개만 결합했고 새 몸체 형상을 만들지
않았습니다. 모델 오프셋·회전=0, 스케일=1이며 패드1 원점입니다.
F.CrtYd는 소켓 3개의 개별 실장 공간입니다. 게이트 보드의 공간은 포함하지 않으므로
장착 공간을 함께 확인하려면 기존 보드 포함 조립형을 사용하십시오.

예제 `Mating_SocketsOnly_Demo`는 두 버전 확인용이고 모든 핀은 NC입니다.
실제 파워보드 회로/배선 설계는 포함하지 않습니다. 다른 PC에서는 KICAD_GITHUB를
사내 공용 저장소 경로로 설정하십시오. 신규 심볼 복제나 공용 원본 모델 교체는 없습니다.
가격과 실물 끼움·삽입력은 미확정입니다.

검증 명령: kicad-cli --version; 실제 회로 sch export netlist; 예제 sch export
netlist/erc; pcb drc --schematic-parity; fp export svg; pcb render top/angled/bottom;
python -m kicad_toolkit validate 각 신규 풋프린트; audit --category connectors.
명령·종료코드·검사 결과는 이 폴더 JSON과 로그에 보존합니다.
기존 공용 링크 2건 및 절대 모델 경로 경고 18건은 별도로 기록합니다.

검증 이미지·로그·JSON은 전달 ZIP의 review 폴더에 보존되어 있습니다.
