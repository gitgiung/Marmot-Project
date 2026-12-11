# 마멋 Blender 작업 인수인계

갱신일 2026-12-11 · 작업 저장소 `C:\Users\User\Documents\GitHub\Marmot-Project`

## 2026-12-11 히말라야 마멋 기립 자세

오늘의 기립 자세 작업은 [Himalayan_Marmot_SourceLOD0_CharcoalCheeks.blend](../Blender/Himalayan_Marmot_SourceLOD0_CharcoalCheeks.blend)에서 이어간다. Blender 5.3.1에서 열면 `Scene`의 `ARM_Marmot`에 `AN_Marmot_Sentry`가 연결되어 있고, 1프레임에서 시작한다. 재생 범위는 1~97프레임이다.

| 부위 | 최종 반영 내용 |
| --- | --- |
| 턱 밑과 가슴 | 히말라야 마멋 사진을 기준으로 턱 밑의 깊은 접힘을 줄이고 가슴까지 둥글게 이어지도록 다듬었다. `SM_Himalayan`의 `Upright Throat and Chest` 및 좌우 회전용 쉐이프 키를 사용한다. |
| 옆구리 털과 겨드랑이 | 털 길이를 대조한 결과, 기립할 때 털 한 올의 길이는 그대로였다. 몸체 표면이 접히며 털이 긴 띠처럼 모여 보였다. `Upright Flank and Underarm` 쉐이프 키로 기립 시 옆구리와 겨드랑이 표면을 다듬었다. |
| 팔과 앞발 | 팔꿈치를 몸통 앞으로 옮겨 아래팔이 묻히는 모습을 줄였다. 마지막 조정에서 어깨와 팔꿈치 위치를 유지하며 손목을 약 26mm 더 내렸고, 앞발 끝이 가슴 앞에서 아래를 향하도록 돌렸다. 마지막 조정 직전보다 앞발 끝의 전방 돌출은 약 21~26mm 줄었다. |

`AN_Marmot_Sentry`와 `AN_Marmot_RearUp`의 팔 회전 키를 수정했다. 턱 밑과 옆구리 쉐이프 키는 `root["Upright_Chest"]`로 강도를 조절하고, 턱 밑의 좌우 회전 보정은 `root["Upright_Chest_Turn"]`으로 섞는다. `RearUp`에서는 일어서고 내려오는 구간에 보정이 점진적으로 연결된다.

- 같은 카메라와 조명으로 렌더링할 때는 `Sentry` 1프레임 정면에서 앞발 높이를, 24프레임 사선에서 아래팔과 옆구리를 비교한다. 고개 반대쪽 회전은 73프레임, 기립 전환은 `RearUp` 15·55프레임에서 확인했다.
- 최종 저장본을 다시 열어 `Sentry` 1·24·49·73·97프레임에서 손목 높이와 앞발 끝 위치를 측정했다. `RearUp` 1~69프레임에서 몸체 메시의 바닥 최저점은 약 −2.83mm였다. 보행·눕기와 `RearUp` 시작·종료의 표본 프레임에서 몸체와 털을 대조했다.
- 오늘 수정분은 Blender에서 검증했다. 기존 게임용 FBX에는 반영하지 않았으며, Unity 임포트와 재생은 미검증이다.

최종 저장본 SHA-256은 `9904F83A2E59158C61C75CF0BEA200A8D05A45F56FEC277A575363EFF174C2DA`이다.

## 히말라야 마멋 작업 시작 지점

기존 게임용 히말라야 마멋 작업의 기준 파일은 [Himalayan_Marmot_SourceLOD0.blend](../Blender/Himalayan_Marmot_SourceLOD0.blend)이다. Blender 5.3.1에서 열면 `Scene`의 `ARM_Marmot`에 `AN_Marmot_Walk_Contact`가 설정되어 있으며 시작 위치는 1프레임이다.

| 파일 | 역할 |
| --- | --- |
| [Himalayan_Marmot.blend](../Blender/Himalayan_Marmot.blend) | 4,808,758삼각형의 고해상도 원본. 몸체 표면과 4K 베이크의 원본이다. |
| [Himalayan_Marmot_Rigged.blend](../Blender/Himalayan_Marmot_Rigged.blend) | 기존 히말라야 마멋 리깅본. 골격 77개, 제약, 기존 액션 19개와 기준 자세의 출처다. 두 입력은 보존용이다. |
| [Himalayan_Marmot_Game.blend](../Blender/Himalayan_Marmot_Game.blend) | 리깅본의 몸체를 기반으로 먼저 만든 29,120삼각형 비교본. 기존 리깅 형태와 일부 표면 결함을 이어받았다. Solid 뷰포트가 Normal 맵을 색상으로 표시하던 문제는 Base Color를 활성 이미지로 지정해 고쳤다. [초기 게임용 파일 검증 기록](HIMALAYAN_GAME_VALIDATION.md) |
| [Himalayan_Marmot_SourceLOD0.blend](../Blender/Himalayan_Marmot_SourceLOD0.blend) | 고해상도 원본에서 직접 재제작한 게임용 기본 작업본. 몸체 25,396삼각형, 캐릭터 전체 27,728삼각형이다. 4K 아틀라스와 먹이·구강 검증 장면이 들어 있다. |
| [Himalayan_Marmot_SourceLOD0.fbx](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0.fbx) | 현재 게임용 내보내기 파일. Blender로 재가져와 27,728삼각형, 본 77개, 캐릭터 테이크 17개를 확인했다. [4K Base Color](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_BaseColor.png) · [4K Tangent Normal](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_Normal.png) · [4K Roughness](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_Roughness.png) |

### 원본 기반 LOD0에서 변경한 내용

- 고해상도 원본에서 몸체 토폴로지를 재구성하고, 원본 표면에서 새 UV에 Base Color·Tangent Normal·Roughness를 각각 4096×4096으로 베이크했다. 입술 절개, 구강, 위·아래 앞니, 잇몸, 혀와 좌우 눈꺼풀을 새로 구성했다.
- 기존 리깅본의 골격·제약·액션을 사용해 새 몸체를 바인딩했다. 기존 리그 좌표와 표면 랜드마크로 기준 자세를 맞추고, 새 몸체에서 웨이트를 계산했다. 기립·눕기·섭취에는 `Source Standing Contact`, `Source Prone Contact`, `Source Bite Clearance` 보정을 적용했다.
- 기존 액션 19개의 키프레임과 핸들 값, 본 이름·부모 관계·바인드 행렬을 대조했다. `AN_Marmot_Blink_Check`를 추가했으며 Blender와 FBX 재가져오기에서 0%·50%·100% 닫힘과 좌우 독립 동작을 확인했다.

### 동작 검증과 재개 시 확인할 항목

| 확인 항목 | 장면·액션과 검증 결과 |
| --- | --- |
| 보행 | `AN_Marmot_Walk_Contact` 1~33프레임. 24fps와 0.110m/s 전진 기준 지지발 최대 수평 이탈 2.66mm, 바닥 최저점 −4.20mm. |
| 기립·기립 유지 | `AN_Marmot_RearUp`, `AN_Marmot_Sentry`. 바닥 최저점은 각각 −3.14mm와 −2.80mm다. 근접 뷰에서는 가슴과 앞다리 경계의 주름이 남아 있다. |
| 눕기 | `AN_Marmot_LieDown_Splayed` 1~121프레임. 89·109프레임에서 옆면과 위쪽 윤곽을 확인한다. 바닥 최저점은 −4.80mm이고 꼬리 본 체인은 약 517.45mm로 유지됐다. |
| 먹이 잡기 | `Food Handling 90mm`, `Food Handling 134mm`에서 집기·들기·놓기를 확인했다. 31프레임에서 오른쪽 앞발은 먹이 표면 기준 1mm 이내였고, 왼쪽 앞발은 각각 **30.37mm·34.51mm** 떨어져 양손 밀착 기준을 충족하지 못했다. |
| 개구·씹기 | `Mouth Rig Check`의 19프레임에서 20° 개구를 확인했다. `Food Eating 90mm`의 46프레임에서 입가 접촉, 56·64프레임에서 씹기를 확인했다. 46프레임의 몸체와 시험 구 겹침은 약 2.32mm다. |
| 눈 깜박임 | `AN_Marmot_Blink_Check`의 5·9프레임에서 왼쪽, 17·21에서 오른쪽, 29·33에서 양쪽이 부분·완전 닫힌다. |

먹이 접촉을 수정할 때는 현재 작업본의 두 `Food Handling` 장면에서 13프레임 부착, 31프레임 최고점, 50프레임 내려놓기, 53프레임 해제를 함께 비교한다. 섭취 장면의 입가 접촉도 다시 확인한다. 위 수치는 히말라야 원본 기반 LOD0의 결과다. [동작별 상세 검증 보고서](HIMALAYAN_SOURCE_LOD0_VALIDATION.md)

FBX 재가져오기는 Blender에서 검증했다. Unity Editor는 라이선스 초기화가 되지 않아 Unity 임포트와 실제 게임 내 재생 검증이 남아 있다. 가져올 때 `Generic` 리그의 루트는 `root`로 지정하고 블렌드 셰이프와 애니메이션을 함께 검사한다.

### 히말라야 파일 식별용 SHA-256

고해상도 원본과 기존 리깅본의 해시는 작업 전후 일치했다.

| 파일 | SHA-256 |
| --- | --- |
| `Himalayan_Marmot.blend` | `1C35B62BBF85F238ED7A20F90AC4FDB6D084B57186FB0F8D1DBC0D4315B56E30` |
| `Himalayan_Marmot_Rigged.blend` | `AD87392F71191D83ECE7561F5A3ADF9BB570DF512B8F274F5E97D40318BC7B2B` |
| `Himalayan_Marmot_SourceLOD0.blend` | `EB856EB77577E0030CDDC81A27F89CD259A644B70279823D99C8C40B76789770` |
| `Himalayan_Marmot_SourceLOD0.fbx` | `33EC93E2A1B96C901B099FF419C067FD0808E0C88C7BC5DC4F0E18EA21249BBD` |

## 알프스 마멋 v16 시작 지점

- 알프스 마멋 작업본은 [marmot_tripo_rig_v16.blend](../Blender/marmot_tripo_rig_v16.blend)다. 사용자는 v16 작업에서 이후 수정도 **이 파일에 저장**하고 새 번호의 버전을 만들지 않기를 요청했다. `.blend1`은 Blender의 백업 파일이다.
- 저장본은 `ARM_Marmot`의 `AN_Marmot_Idle` 1프레임에서 열린다. 눕기 자세를 확인하려면 `AN_Marmot_LieDown_Splayed`를 선택한다. 89·109프레임은 누운 자세의 실루엣을, 0·60·120프레임은 꼬리 길이와 자세 전환을 비교하기 좋다.
- `SM_Marmot`은 변형 메시이고 `HAIR_Marmot`의 Geometry Nodes는 이 표면을 따라 털을 변형한다. 모델은 머리 방향이 월드 +X, 위쪽이 +Z다.
- [기존 리깅 명세](MARMOT_RIG_SPEC.md)는 초기 설계 자료다. 실제 본 이름과 구조는 v16 파일에서 확인한다. 이번 작업은 Blender에서 검증했으며 Unity 가져오기나 내보내기 테스트는 수행하지 않았다.

## v16 레퍼런스와 작업 결과

| 확인 부위 | 목표와 구현 | 검증 결과 |
| --- | --- | --- |
| [앞목과 가슴](Reference/01-neck-and-chest.png) | 옆에서 턱 높이를 유지하면서 앞목과 앞가슴을 낮추고, 머리 뒤에서 어깨로 이어지는 윤곽을 완만하게 정리했다. `Prone - Neck and Chest Contact` 쉐이프 키를 사용한다. | 89프레임에서 털을 제외한 메시 기준, 앞목 아래 최대 간격이 약 8.5cm에서 2.8cm로 줄었다. 턱 아래는 약 0.6cm였다. |
| [위에서 본 몸통과 발](Reference/02-top-silhouette.png) | 붉은 선을 참고해 골반 옆의 돌출을 줄이고 몸통 옆선이 거의 평행하게 이어지도록 다듬었다. `Prone - Torso Silhouette` 쉐이프 키를 추가하고 양쪽 `leg_upper`, `leg_lower`, `foot` 본의 58~121프레임 위치·회전 키를 조정해 뒷발이 바깥쪽을 향하게 했다. | 109프레임의 정수직 뷰와 옆 뷰를 확인했다. v15의 턱·앞목 높이가 유지됐고, 1~121프레임에서 기존 대비 바닥 관통이 늘지 않았다. |
| [꼬리 길이](Reference/03-tail-length.png) | 눕기 액션의 `tail_00`~`tail_04` 스케일 키가 시작 이후 줄어들어 꼬리가 짧아졌다. 해당 스케일 키와 핸들을 시작 프레임 값인 축별 1.0으로 고정했다. 회전 키는 유지했다. | 수정 전 120프레임의 꼬리 본 합산 길이는 25.4cm였다. 최종 저장본을 다시 열어 0~121프레임에서 약 51.7cm로 유지되는 것을 확인했다. 꼬리 웨이트가 높은 정점의 바닥 관통은 추가되지 않았다. 56프레임의 기존 최저점은 바닥보다 약 1mm 아래였다. |

앞목·몸통 쉐이프 키의 드라이버는 `ARM_Marmot`의 `pose.bones["root"]["prone_flesh"]`를 0~1로 제한해서 사용한다. 다른 액션에서 돌아올 때 `root["ik"]`가 1로 남아 발 위치가 달라지는 경우를 확인했다. 눕기 액션의 기준은 `root["ik"] = 0.0`이다.

### Action Editor에서 액션 전환

- 마멋 리그 액션 16개는 `ARM_Marmot` 슬롯을 사용한다. 내부 식별자는 `OBARM_Marmot`이다. 이전에는 일부 액션의 슬롯 이름이 `Alps Marmot Rig`여서 액션 이름만 바뀌고 대상 슬롯이 비어 있던 문제가 있었다. 슬롯 이름을 통일한 저장본에서 16개 모두 자동 연결을 확인했다.
- 작업 장면에서 `ARM_Marmot`을 선택하고 Action Editor의 액션 드롭다운을 사용한다. 액션을 골라도 현재 프레임은 유지되므로, 짧은 액션을 확인할 때는 그 액션의 프레임 범위 안으로 재생 헤드를 옮긴다. 먹이와 소켓까지 함께 보려면 아래에 적힌 전용 장면을 연다.

## v16 보행·기립 재검증과 먹이 잡기

- v16의 `AN_Marmot_Walk_Contact`를 24fps, 전진 속도 0.110m/s, 반 프레임 간격으로 측정했다. 발별 지지 구간은 왼쪽 앞발 9~29, 오른쪽 앞발 1~16, 왼쪽 뒷발 1~21, 오른쪽 뒷발 17~33프레임이다. 각 구간 시작에 바닥에 가까운 정점 12개의 평균 수평 위치를 추적했다. 최대 수평 이탈은 2.526mm, 몸체 메시의 최저점은 -0.105mm였다. 시험 허용치 4.84mm 이내다.
- 최신 `RearUp` 1~24 → `Sentry` 1~49 → `RearUp` 25~69프레임에서 기립 중 앞발이 바닥에서 떨어졌고, 전체 시퀀스의 뒷발 기준면 편차는 최대 1.519mm였다.
- 앞발 두 쪽의 손목·발가락 경계 정점 663개에 웨이트를 재배분했다. 기존 액션 10개, 정수 프레임 642개에서 변경 정점의 이동을 1mm 이내로 제한했다. 비교한 분할 이음새 130쌍에서 간격은 늘지 않았다. 기존 액션의 최대 추가 바닥 관통은 약 0.067mm였다. 손목·발가락 표면의 늘어남은 감소했지만, 작은 먹이를 감싸는 자세에 머무는 늘어남은 추가 시각 검수가 필요하다.
- `POSE_Marmot_Grip_90mm`, `POSE_Marmot_Grip_134mm`는 1프레임짜리 양손 접촉 포즈 에셋이다. Action Editor에서 해당 액션과 슬롯을 지정해 확인한다. 액션의 `test_sphere_center`와 `test_sphere_diameter_m`에 시험 구체의 월드 중심·지름을 기록했다. 구체는 파일에 포함하지 않았다. 메시 기준 손바닥과 구 표면의 간격은 90mm 구에서 왼쪽 1.77mm·오른쪽 0.80mm, 134mm 구에서 왼쪽 4.20mm·오른쪽 0.80mm였다. 두 정지 포즈에서 메시 표면과 구는 관통하지 않았다.

### 잡기·들기·놓기 시퀀스

- Blender 상단의 Scene 선택기에서 `Food Handling 90mm` 또는 `Food Handling 134mm`를 선택하고 1프레임부터 재생한다. `Numpad 0`은 검증용 카메라 뷰다. 두 장면에 시험 구, 받침대, 왼쪽 앞발 소켓과 리그 미리보기 복제본을 두었다. 복제 리그는 각 검증 장면에서 독립적으로 애니메이션을 재생하므로, 작업 리그를 다시 수정하면 미리보기에도 반영해서 재검증한다.
- 리그 액션은 `AN_Marmot_FoodHandling_90mm`와 `AN_Marmot_FoodHandling_134mm`다. 24fps, 1~65프레임이며 7 접근, 13 부착, 19 들어 올리기 시작, 31 최고점, 37 내려놓기 시작, 50 받침대에 놓기, 53 해제, 65 복귀 순서다. 구의 `AN_FoodSphere_Attach_90mm` 또는 `AN_FoodSphere_Attach_134mm`가 왼쪽 앞발의 `FoodSocket_L_*` 제약을 전환한다. 오른쪽 앞발은 같은 구의 경로에 맞춰 베이크한 위치·회전 키로 접촉을 유지한다.
- 두 장면을 반 프레임 간격으로 검사했다. 구는 95mm 들어 올려졌고, 부착·해제 경계에서 위치 점프는 측정 정밀도 수준이었다. 90mm 구의 손바닥 아래 최대 간격은 왼쪽 1.77mm·오른쪽 0.80mm, 134mm 구는 왼쪽 4.20mm·오른쪽 0.84mm였다. 털을 제외한 메시 표면과 구의 관통은 없었다.
- 90mm 구를 입가까지 가져가 씹는 연속 동작은 별도의 `Food Eating 90mm` 장면에 있다.

## v16 입술·턱·혀·치아 리그

- `SM_Marmot`의 입술 주름을 따라 기존 엣지 17개를 분리하고 양쪽 입꼬리는 연결한 상태로 유지했다. 몸체 메시에는 정점 18개가 추가됐다. 네 개의 쉐이프 키 좌표를 기존 정점과 대조했고, 본 작업 장면 90프레임의 닫힌 입에서 기존 메시 위치를 유지했다.
- `ARM_Marmot`에 `head → jaw → tongue_01 → tongue_02`를 추가했다. 턱은 로컬 **-X 방향**으로 열며, 현재 확인 범위는 0~20도다. `Marmot Oral Rig` 컬렉션의 윗앞니·윗잇몸은 `head`, 아랫앞니·아랫잇몸은 `jaw`에 고정돼 있다. 구강 표면은 입술을 따라 변형되고 혀는 두 본으로 나눠 굽힌다. 기존 액션에는 턱·혀의 중립 키를 추가했다.
- Blender의 Scene 선택기에서 `Mouth Rig Check`를 선택하면 `AN_Marmot_MouthRig_Check`를 확인할 수 있다. 1프레임 닫힘, 9프레임 10도 개구, 19프레임 20도 개구, 27프레임 혀뿌리, 34프레임 혀끝, 51프레임 닫힘을 검사했다. 20도에서 위아래 입술의 최대 수직 간격은 27.37mm였다. 위·아래 앞니는 각각 지정한 본을 따라갔다.
- 아랫앞니의 기준점은 닫힌 자세에서 입술에 가려지고 검증 카메라의 20도 개구 자세에서 드러난다. 전체 개폐 동작을 반 프레임 간격으로 검사한 101개 시점에서 위아래 앞니는 서로 겹치지 않았다. 구강 표면은 입술 경계 정점을 고정하고 안쪽에만 서브디비전 보정을 추가했다. 외부 얼굴 실루엣은 유지했다.

## v16 먹이를 입가로 가져가 씹기

- Blender의 Scene 선택기에서 `Food Eating 90mm`를 열고 1~110프레임을 재생한다. 섭취 검증은 90mm 시험 구 기준이다.
- `AN_Marmot_FoodEat_90mm`의 주요 프레임은 13 부착, 46 입가 접촉, 48 한입 자국, 56·64 씹기, 95 받침대에 내려놓기, 98 해제다. 왼쪽 앞발 소켓이 구를 유지하고, 오른쪽 앞발은 양손 접촉에 맞춰 베이크한 키로 따라간다. 구의 `Bite mark` 쉐이프 키가 접촉한 면을 국소적으로 안으로 변형한다.
- 저장본을 반 프레임 간격으로 219개 시점에서 검사했다. 잡는 동안 두 손바닥의 최대 간격은 1.77mm, 46프레임의 입술 간격은 4.07mm였다. 구와 털을 제외한 메시의 최소 간격은 0.80mm였다. 부착·해제 때 위치가 튀지 않았고, 위·아래 앞니와 혀끝의 관통도 검출되지 않았다. 혀끝과 구강 표면의 최소 간격은 약 0.88mm였다.
- 이 장면은 시험 구로 한입 물고 씹는 동작을 검증한다. 씹는 두 구간의 턱 개구는 각각 약 10도와 11도다. 음식 조각의 이동·삼킴, 눈 깜박임, Unity 연동은 미검증이다.

## v16 환경 초기화 후 확인

1. 저장소 루트에서 `git status --short`를 확인하고 `Blender/marmot_tripo_rig_v16.blend`를 찾는다. v16은 Git 추적 중이며 이번 보행·잡기 작업은 로컬 변경이다. 초기 인수인계 ZIP은 이번 잡기 작업 이전에 만들어졌으므로 아래 해시로 최신본을 식별한다.
2. Blender에서 v16을 열고 `ARM_Marmot`의 활성 액션과 슬롯을 확인한다. 눕기 자세를 확인할 경우 `AN_Marmot_LieDown_Splayed`를 선택하고 109프레임에서 위·옆 뷰를, 0·60·120프레임에서 꼬리를 확인한다. 바닥 접촉을 비교할 때는 동일한 각도와 월드 `Z = 0` 기준을 사용한다.
3. Blender MCP 연결이 있으면 현재 파일 경로와 작업 중인 변경을 확인하고 그 세션을 사용한다. 마지막 꼬리 수정 때는 `localhost:9876`에 연결할 수 없어 Blender 5.3.1의 백그라운드 실행으로 수정과 재검증을 진행했다. 다음 명령은 파일을 읽어 활성 액션과 프레임을 확인한다.

   ```powershell
   & 'C:/Program Files/Blender Foundation/Blender 5.3/blender.exe' -b 'Blender/marmot_tripo_rig_v16.blend' --python-exit-code 1 --python-expr "import bpy; s=bpy.context.scene; a=bpy.data.objects['ARM_Marmot']; print(s.frame_current, a.animation_data.action.name)"
   ```

4. 최신 사용자 지시부터 확인한다. 다음 수정은 대상 프레임과 뷰를 먼저 확인하고, v16에 저장한 뒤 같은 파일을 다시 열어 확인한다.

현재 저장본을 식별하는 SHA-256은 `2878C34261E8D4F27E30DF5A63134EAFFA2FA03316D79841CADD8900C6B2358F`이다. 이후 v16을 갱신하면 이 문서의 갱신일, 검증 결과 및 해시를 함께 갱신한다.
