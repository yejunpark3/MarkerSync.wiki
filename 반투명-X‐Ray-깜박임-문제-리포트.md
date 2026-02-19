
## 1. 현상
* 반투명 처리된 전차 뒤쪽 내부 구조(메시)가 카메라 위치나 각도에 따라 보였다가 사라지는 깜박임 발생
* 두 오브젝트가 동일 위치이거나 매우 근접할 때는 정상 표시되는 경향이 있으나, 부분 겹침 또는 내부 삽입 조건에서 비정상 빈도가 증가함
* 특정 카메라 각도에서 내부 메시가 갑작스럽게 소실되는 현상이 촬영 중에도 재현됨

## 2. 원인 분석

**렌더링 정렬 방식의 구조적 한계**
* RealityKit은 반투명 오브젝트를 Depth Buffer에 기록하지 않음. Depth Test는 수행하되 Depth Write가 없어 픽셀 단위 깊이 정보를 보존하지 못함
* 반투명 오브젝트 간 렌더링 순서를 픽셀 단위가 아닌 오브젝트 중심 거리 기준으로만 정렬 → 카메라 위치에 따라 렌더 순서가 달라져 내부가 보이거나 가려지는 현상 발생

**엔진 API 제약**
* visionOS에서는 `RealityKit/RealityKit.h` 헤더가 존재하지 않아 RealityKit CustomMaterial + Metal Shader 직접 사용이 불가능
* 깜박임의 근본 해결책인 Order-Independent Transparency(OIT)를 RealityKit / Reality Composer Pro 기본 기능으로는 구현할 수 없음

## 3. 해결 가능성 검토

| 방법 | 깜박임 해결 가능 여부 | 비고 |
|---|---|---|
| RealityKit opacity 조절 (현재) | ❌ 불가 | 오브젝트 단위 투명도, 픽셀 정밀도 없음 |
| Shader Graph (현재) | ❌ 불가 | OIT 미지원, 정렬 문제 그대로 존재 |

## 4. 결론 및 상태
* 깜박임을 완전히 없애는 것은 현재 아키텍처(RealityKit + Shader Graph)로는 불가능. 
* 우회 방식(빗금·텍스처 오버레이 등 시각적 보완)으로 사용성 개선 중

## 참고
* **#28** (open) — RealityKit 투명 렌더링 한계 및 Metal OIT 구현 방법 분석 보고
* **#34** (open) — 투명도 버그 재현 테스트 결과 및 주간 보고 (Cube/Sphere 조건별 실험)
* **#24** (open) — visionOS에서 CustomMaterial + Metal Shader 사용 불가 원인 및 대안 정리

## 애플 공식 문서

### 렌더링 정렬 구조적 한계 관련

* [Explore rendering for spatial computing — WWDC23](https://developer.apple.com/videos/play/wwdc2023/10095/)
RealityKit의 ShaderGraphMaterial 소개 및 opacity 처리 방식, opacity 맵 mipmap을 통한 깜박임 완화 권고. 반투명 오브젝트의 깜박임 현상과 완화 방법을 공식적으로 다룸
* [Transparency Not Rendered Properly — Apple Developer Forums](https://developer.apple.com/forums/thread/749835)
다중 반투명 메시 겹침 시 RealityKit이 일부 오브젝트 렌더를 건너뛰는 Depth sorting 버그를 Apple 엔지니어가 공식 인지한 포럼 스레드. "Blocking issue"로 보고됨
* [sceneUnderstanding occlusion / Transparent blending — Apple Developer Forums](https://developer.apple.com/forums/thread/764018)
반투명 오브젝트 간 블렌딩 결과가 플랫폼 버전(visionOS 2, iOS 18)에 따라 달라지며, 일부 동작은 의도적 변경임을 Apple이 공식 확인한 스레드

### CustomMaterial + Metal Shader 사용 불가 관련

* [Modifying RealityKit rendering using custom materials — Apple Developer Documentation](https://developer.apple.com/documentation/realitykit/modifying-realitykit-rendering-using-custom-materials)
Metal shader 함수를 통한 커스텀 렌더링 효과 작성 방법 공식 문서. visionOS에서는 RealityKit/RealityKit.h 부재로 이 방식이 적용 불가함을 #24 이슈에서 확인
* [ShaderGraphMaterial — Apple Developer Documentation](https://developer.apple.com/documentation/realitykit/shadergraphmaterial)
visionOS에서 CustomMaterial 대신 사용해야 하는 공식 대안 머티리얼. Reality Composer Pro의 Shader Graph 에디터 또는 MaterialX 파일 기반으로 동작
* [Explore materials in Reality Composer Pro — WWDC23](https://developer.apple.com/videos/play/wwdc2023/10202/)
visionOS에서 CustomMaterial(Metal) 대신 ShaderGraphMaterial을 도입한 배경과 구조 설명. "visionOS won't allow custom shaders"를 Apple이 공식 확인


# Vision Pro 투명 객체 렌더링 이슈 보고서

## 1. 현상 개요

**문제**: Apple Vision Pro에서 투명 객체 표시 시 카메라 각도별 깜빡임 현상 발생  
**영향**: K2 전차 X-Ray 모드에서 내부 부품 가시성 불안정


## 2. 공식 확인 사항

### Apple 포럼 다수 보고 (2021년~현재)

### WWDC 세션 "알려진 제약사항" 명시

### 추가 참고 자료


## 3. 해결 방안

### 대체 시각 효과 제안

**옵션 1: 빗금 패턴 (Hatching)**
- 외피에 사선 텍스처 적용
- 내부 구조 명확히 표시
- 깜빡임 없음

**옵션 2: 와이어프레임 (Wireframe)**
- 외피를 선 구조로 표시
- 내부 완전 노출
- 안정적 렌더링

## 4. 결론

**현황**: Apple 플랫폼의 구조적 제약사항 - 현재 완벽한 해결 불가  
**업계 표준**: 대체 시각 효과 우회 방법 채택  
**권장**: 옵션 1(빗금) 또는 옵션 2(와이어프레임) 적용

---


https://github.com/user-attachments/assets/4356550e-a949-4138-a584-33de1638e9b2

https://github.com/user-attachments/assets/a4906803-d31f-465b-ac4e-e1e28e8d7f0c

https://github.com/user-attachments/assets/785e3d72-4c5a-47ad-a8cb-b7a3e63eb9e5

<img width="1461" height="1159" alt="10" src="https://github.com/user-attac

https://github.com/user-attachments/assets/762a84b4-3cdc-49dc-9f17-b605b9273a91

hments/assets/a5ebdfb2-20f0-4213-be62-9a9bb30167f8" />

https://github.com/user-attachments/assets/91bbeece-a5af-4a67-9959-2b530fc4c027


https://github.com/user-attachments/assets/e640c85c-f14b-43fb-93ec-4b8a203d3cfd


https://github.com/user-attachments/assets/1f876b4e-b3dd-4487-b3f5-902baf62898b


https://github.com/user-attachments/assets/d0993e49-3393-4817-90eb-fafe4c4fc5b3


https://github.com/user-attachments/assets/7ec8ab1a-cd5b-446f-aaa7-d1b623a831ba


https://github.com/user-attachments/assets/c3068ce5-14e8-411b-bb03-34c3b538d306


https://github.com/user-attachments/assets/cd42d136-bd94-4933-b833-d75e1d400723


https://github.com/user-attachments/assets/230480d3-7b11-4b3c-abd0-a8cf2faac523



https://github.com/user-attachments/assets/bae8381f-0d4e-4e73-bf2a-bcaec1e17dcd
