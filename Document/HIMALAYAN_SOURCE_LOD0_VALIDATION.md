# 히말라야 마멋 고해상도 원본 기반 LOD0

2026-12-10 · Blender 5.3.1

## 제작 출처

[고해상도 원본](../Blender/Himalayan_Marmot.blend)의 4,808,758삼각형 몸체를 표면 재구성과 부위별 정리의 입력으로 사용했다. 새 몸체는 25,396삼각형이다. 입술 절개, 구강, 앞니, 잇몸, 혀와 눈꺼풀을 새로 만들었다. 캐릭터 전체는 9개 메시와 **27,728삼각형**이다.

[기존 리깅본](../Blender/Himalayan_Marmot_Rigged.blend)에서 77개 본, 리그 제약과 기존 액션 19개를 가져왔다. 기준 자세를 맞출 때 기존 리그 좌표와 표면 랜드마크를 참조했다. 새 몸체에서 스킨 웨이트를 계산하고 기립·눕기·섭취 접촉 보정과 좌우 깜박임을 추가했다. 기존 캐릭터 메시나 웨이트를 새 파일의 캐릭터에 복사하지 않았다.

원본의 전체 고해상도 메시에서 새 UV로 Base Color, Tangent Normal, Roughness를 각각 **4096×4096**으로 베이크했다. 새 구강과 눈꺼풀은 같은 아틀라스의 별도 영역을 사용한다. 작업 전후 원본과 기존 리깅본의 SHA-256이 각각 일치했다.

## 산출물

- [게임용 Blender 파일](../Blender/Himalayan_Marmot_SourceLOD0.blend)에는 4K 맵과 검증 장면이 들어 있다.
- [게임용 FBX](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0.fbx)를 Blender에서 다시 가져와 **27,728삼각형**, **77개 본**, **캐릭터 테이크 17개**를 확인했다. 먹이와 받침대는 Blender 검증 장면에 있다.
- [Base Color](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_BaseColor.png) · [Tangent Normal](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_Normal.png) · [Roughness](../Model/Himalayan_Marmot_SourceLOD0/Himalayan_Marmot_SourceLOD0_Roughness.png)

## 동작 검증

동작은 Blender에서 반 프레임 간격으로 샘플링했다. 바닥 높이는 월드 Z=0, 먹이 간격은 테스트 구 표면을 기준으로 측정했다.

| 동작 | 결과 |
| --- | --- |
| 사족보행 | 65개 시점. 0.110m/s 전진 기준 지지발 최대 수평 이탈 2.66mm, 바닥 최저점 −4.20mm. |
| 기립과 기립 유지 | 각각 137개·193개 시점. 바닥 최저점은 −3.14mm·−2.80mm. 가까운 시점에서는 가슴과 앞다리 경계에 주름이 보인다. |
| 눕기 | 241개 시점. 바닥 최저점 −4.80mm. 꼬리 본 체인은 약 517.45mm로 유지됐다. |
| 90mm 및 134mm 먹이 잡기 | 각각 129개 시점에서 집기·들기·놓기 동작을 확인했다. 31프레임의 왼쪽 앞발 간격은 각각 30.37mm·34.51mm였다. 오른쪽은 먹이 표면에서 1mm 이내였다. 양손 밀착은 기준 미달이다. |
| 입 벌리기와 씹기 | 구강 시험 101개 시점, 90mm 섭취 219개 시점. 20° 개구에서 앞니와 구강을 확인했다. 입에 대는 46프레임의 몸체와 시험 구 겹침은 약 2.32mm였다. |
| 눈 깜박임 | 97개 시점. `AN_Marmot_Blink_Check`의 5·9프레임은 왼쪽, 17·21은 오른쪽, 29·33은 양쪽의 부분·완전 닫힘이다. FBX 재가져오기에서도 각각 0%·50%·100%와 좌우 독립성을 확인했다. |

FBX에서도 보행·기립·눕기·잡기·씹기·개구의 본 동작과 눕기·섭취 블렌드 셰이프를 재생했다. Unity에서의 임포트와 프로젝트 내 재생은 검증 범위에 포함하지 않았다.
