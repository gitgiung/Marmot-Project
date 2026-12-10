# 마멋 Blender 작업 인수인계

갱신일 2026-12-10 · 작업 저장소 `C:\Users\User\Documents\GitHub\Marmot-Project`

## 시작 지점

- 작업본은 [marmot_tripo_rig_v16.blend](../Blender/marmot_tripo_rig_v16.blend)다. 사용자는 이후 수정도 **이 파일에 저장**하고 새 번호의 버전을 만들지 않기를 요청했다. `.blend1`은 Blender의 백업 파일이다.
- 저장본은 114프레임에 있다. `ARM_Marmot`의 활성 액션 `AN_Marmot_LieDown_Splayed`가 작업 대상이다. 89·109프레임은 누운 자세의 실루엣을, 0·60·120프레임은 꼬리 길이와 자세 전환을 비교하기 좋다.
- `SM_Marmot`은 변형 메시이고 `HAIR_Marmot`의 Geometry Nodes는 이 표면을 따라 털을 변형한다. 모델은 머리 방향이 월드 +X, 위쪽이 +Z다.
- [기존 리깅 명세](MARMOT_RIG_SPEC.md)는 초기 설계 자료다. 실제 본 이름과 구조는 v16 파일에서 확인한다. 이번 작업은 Blender에서 검증했으며 Unity 가져오기나 내보내기 테스트는 수행하지 않았다.

## 레퍼런스와 작업 결과

| 확인 부위 | 목표와 구현 | 검증 결과 |
| --- | --- | --- |
| [앞목과 가슴](Reference/01-neck-and-chest.png) | 옆에서 턱 높이를 유지하면서 앞목과 앞가슴을 낮추고, 머리 뒤에서 어깨로 이어지는 윤곽을 완만하게 정리했다. `Prone - Neck and Chest Contact` 쉐이프 키를 사용한다. | 89프레임에서 털을 제외한 메시 기준, 앞목 아래 최대 간격이 약 8.5cm에서 2.8cm로 줄었다. 턱 아래는 약 0.6cm였다. |
| [위에서 본 몸통과 발](Reference/02-top-silhouette.png) | 붉은 선을 참고해 골반 옆의 돌출을 줄이고 몸통 옆선이 거의 평행하게 이어지도록 다듬었다. `Prone - Torso Silhouette` 쉐이프 키를 추가하고 양쪽 `leg_upper`, `leg_lower`, `foot` 본의 58~121프레임 위치·회전 키를 조정해 뒷발이 바깥쪽을 향하게 했다. | 109프레임의 정수직 뷰와 옆 뷰를 확인했다. v15의 턱·앞목 높이가 유지됐고, 1~121프레임에서 기존 대비 바닥 관통이 늘지 않았다. |
| [꼬리 길이](Reference/03-tail-length.png) | 눕기 액션의 `tail_00`~`tail_04` 스케일 키가 시작 이후 줄어들어 꼬리가 짧아졌다. 해당 스케일 키와 핸들을 시작 프레임 값인 축별 1.0으로 고정했다. 회전 키는 유지했다. | 수정 전 120프레임의 꼬리 본 합산 길이는 25.4cm였다. 최종 저장본을 다시 열어 0~121프레임에서 약 51.7cm로 유지되는 것을 확인했다. 꼬리 웨이트가 높은 정점의 바닥 관통은 추가되지 않았다. 56프레임의 기존 최저점은 바닥보다 약 1mm 아래였다. |

앞목·몸통 쉐이프 키의 드라이버는 `ARM_Marmot`의 `pose.bones["root"]["prone_flesh"]`를 0~1로 제한해서 사용한다. 다른 액션을 스크립트로 검사할 때는 액션과 함께 **해당 슬롯**을 지정해야 값이 정상 평가된다. 다른 액션에서 돌아올 때 `root["ik"]`가 1로 남아 발 위치가 달라지는 경우를 확인했다. 눕기 액션의 저장본 기준은 `root["ik"] = 0.0`이다.

## 환경 초기화 후 확인

1. 저장소 루트에서 `git status --short`를 확인하고 `Blender/marmot_tripo_rig_v16.blend`를 찾는다. 2026-12-10 기준 v16은 로컬의 Git 미추적 파일이었다. Git 체크아웃에 v16이 없으면 인수인계 ZIP 또는 별도로 보관한 v16을 복원한다. v14는 앞목·몸통·꼬리 수정 이전 상태다.
2. Blender에서 v16을 열고 `ARM_Marmot`의 활성 액션과 슬롯을 확인한다. 109프레임에서 위·옆 뷰를, 0·60·120프레임에서 꼬리를 확인한다. 바닥 접촉을 비교할 때는 동일한 각도와 월드 `Z = 0` 기준을 사용한다.
3. Blender MCP 연결이 있으면 현재 파일 경로와 작업 중인 변경을 확인하고 그 세션을 사용한다. 마지막 꼬리 수정 때는 `localhost:9876`에 연결할 수 없어 Blender 5.3.1의 백그라운드 실행으로 수정과 재검증을 진행했다. 다음 명령은 파일을 읽어 활성 액션과 프레임을 확인한다.

   ```powershell
   & 'C:/Program Files/Blender Foundation/Blender 5.3/blender.exe' -b 'Blender/marmot_tripo_rig_v16.blend' --python-exit-code 1 --python-expr "import bpy; s=bpy.context.scene; a=bpy.data.objects['ARM_Marmot']; print(s.frame_current, a.animation_data.action.name)"
   ```

4. 최신 사용자 지시부터 확인한다. 인수 시점에 추가 수정 요청은 없었다. 다음 수정은 대상 프레임과 뷰를 먼저 확인하고, v16에 저장한 뒤 같은 파일을 다시 열어 확인한다.

현재 저장본을 식별하는 SHA-256은 `1270206E4656B3D7154EDC773718241B9C0F0D145DA2D3806A66A61275C446E9`이다. 이후 v16을 갱신하면 이 문서의 갱신일, 검증 결과 및 해시를 함께 갱신한다.
