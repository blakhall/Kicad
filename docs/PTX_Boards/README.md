# PTX PFC / Inverter 전기도면용 보드 심볼

공용 `${KICAD_GITHUB}/symbols/WPO_Board.kicad_sym`에 등록한다. 시스템 전기도면의 보드 어셈블리 표현이며 실제 PCB 설계용 개별 커넥터 심볼과 구분한다.

| 심볼 | 유닛 | 전기 접점 | 용도 |
|---|---|---:|---|
| WPO_Board:PTX_PFC_Board | A 전력, B J9001 제어 | 27 | AC 입력·PE/FG, DC 출력 2쌍, 20핀 제어 |
| WPO_Board:PTX_Inverter_Board | A 전력, B J9001 제어, C 게이트A, D 게이트B | 44 | DC 입력·공진 출력, 20핀 제어, 게이트 소켓 6개 |

같은 보드의 A/B/C/D 유닛에는 **같은 Reference**를 사용한다. 예: BD1A/BD1B는 PFC 한 개이며, BD2A/BD2B/BD2C/BD2D는 인버터 한 개이다. KiCad 심볼 선택창에서 PTX_PFC_Board 또는 PTX_Inverter_Board를 검색한다. 새 등록 이후 이미 열린 선택창은 닫고 다시 연다. 게이트 A/B 유닛은 인버터 측 실제 소켓을 표시하며 게이트 드라이버 보드 자체는 별도 어셈블리다.

핀 번호 `J9001_1`은 해당 보드 원본 J9001의 물리 1번 접점이다. 서로 다른 보드의 같은 J9001 이름을 서로 호환된다는 뜻으로 해석하지 않는다. GND와 반복 전원 접점도 각각 유지한다. 보드 내부 같은 넷의 접점 연결은 pinmap.json에 기록하며, 이 심볼만으로 내부 단락이나 전원 방향/전압 적합성을 ERC가 보증하지 않는다. 모든 연결 접점은 passive, 실제 미사용 PFC J9001 19/20은 no_connect다. 게이트 KS_AH/KS_AL/KS_BH/KS_BL은 Kelvin 리턴이며 CTRL_GND가 아니다.

PFC J1/J2는 AC_L/AC_N 설명 별칭이며 실제 원본 넷은 pinmap.json에 보존한다. 인버터 J7/J8의 WPT_OUT_A/B는 공진 AC 출력 접점 구분용 별칭이며 DC +/- 극성 표시가 아니다. Keystone 8174의 동일 번호 패드 4개는 한 물리 단자의 복수 동박이므로 핀 하나로 표현했다. 반면 별도 GND 접점은 합치지 않았다. PFC H1 M4 접지 체결 접점은 포함하며 H2/H3 비도금 고정홀은 전기 접점이 없어 제외했다.

필수 8필드 유지: Reference/Value 표시, 나머지 숨김. Manufacturer는 사내 보드 관리명 WiPowerOne이다. 정식 어셈블리 PartNumber/Cost/Datasheet는 미정으로 빈 값이며 Value 이름을 구매 품번으로 단정하지 않는다. Footprint는 전기도면용이라 의도적으로 비워 두었다. **on_board=no, in_pos_files=no, exclude_from_sim=yes, in_bom=yes**: PCB/좌표 출력 없이 보드 단위 시스템 BOM에 한 행으로 표현한다. 보드 내부 부품 BOM/제작 데이터는 원래 PFC·인버터 프로젝트에서 출력한다.

핀 원점 2.54mm(100mil) 그리드, 핀 길이 7.62mm, 핀명/핀번호/필드 1.27mm(50mil), 본체 외곽 0.254mm(10mil), 배경 채움과 유닛 중심 원점을 적용했다.

기준 치수는 실제 저장 Edge.Cuts인 **PFC 350×170mm / 인버터 200×130mm**다. PFC 원본 Dwgs.User의 350×130mm 표기는 오래된 주석이며 이번 라이브러리 작업에서 원본 외곽이나 주석을 수정하지 않았다.

## 검증

- 실제 PFC 126부품/122넷, 인버터69부품/50넷 네이티브 넷리스트에서 외부 71접점을 추출하고 실제 PCB 패드 번호·넷과 대조했다.
- 신규2심볼, 총6유닛의 필수8필드·표시 설정, 고유핀번호, 그리드/폰트/외곽/핀 길이를 검사했다. 리뷰 회로는 의도적으로 NC 표시한 라이브러리 검토용이며 시스템 완성회로 ERC가 아니다.
- `python -m kicad_toolkit validate .../new_symbols.kicad_sym`:2통과/0실패. `kicad-cli sch export netlist`, `sch erc`, `sch export svg` 실행 및 실제 렌더 확인. 기존14심볼의 텍스트/AST 동일, 원본 PFC/인버터 CAD SHA-256 동일.
- `python -m kicad_toolkit audit --category WPO_Board`: 기존 DRV_Board/DSP_Board/GAPowerBoard/VAControlBoard/VAPowerBoard의 풋프린트 `-` 참조5개 때문에 전체감사 failed다. 신규2심볼의 실패는0이다. 기존 자산은 변경하지 않았다.
- source_full_sheet_audit.json은 원본13시트 전체의 필수필드/표시와195부품의 핀/PCB넷 대조 결과, 기존 미확정 필드 목록을 보존한다. 인버터 L5/L6의 기존 풋프린트 전용3/4 패드는 원본 MechanicalStatus대로 모두 미배선이며 심볼 전기핀과 구분해 기록했다.

KiCad 규정: [그리드·핀 번호·길이](https://klc.kicad.org/symbol/s4/s4.1/), [문자](https://klc.kicad.org/symbol/s3/s3.2/), [외곽선](https://klc.kicad.org/symbol/s3/s3.3/), [원점](https://klc.kicad.org/symbol/s3/s3.1/).

재현 스크립트: build_wpo_ptx_boards_20261006.py / verify_wpo_ptx_boards_20261006.ps1 / render_wpo_ptx_boards_20261006.cjs. 공용 제작 경로 scripts 사본은 `python -B <script> <mode> <PTX프로젝트절대경로>`로 해당 원본 위치를 전달한다. native검증 wrapper는 `-ProjectRoot <PTX경로>`를 지원한다. 이미 존재하는 before/build/publication 산출물이 있으면 해당 단계를 재실행하지 않는다. 다른 설계 개정은 새 날짜·검증 디렉터리의 별도 릴리즈로 수행한다. 초기 검토 파일 줄바꿈 파싱 실패와 수정 후 최종 성공 결과를 구분해 보존했다.

![PFC symbols](PFC_symbols.png)
![Inverter symbols](Inverter_symbols.png)
