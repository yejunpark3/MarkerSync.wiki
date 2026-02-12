# Selectable 모델 네이밍 및 제어

## 1. 개요

**목적**: K2 전차 내부 부품의 선택적 가시성 제어  
**방식**: `Selectable_` 접두사 기반 자동 인식 시스템  
**적용 시점**: SSK 3D 모델 제작 단계


## 2. 모델 네이밍 규칙

### 기본 원칙
- **가시성 제어 대상**: 모델명 앞에 `Selectable_` 접두사 필수
- **비제어 대상**: 일반 모델명 사용 (접두사 없음)

### 네이밍 예시

**✅ 올바른 예시**
```
Selectable_Missile_Turret      // 미사일 포탑
Selectable_Hull_Armor          // 차체 장갑
Selectable_Engine_Block        // 엔진 블록
Selectable_Fire_Control_System // 사격통제장치
```

**❌ 잘못된 예시**
```
Missile_Turret_Selectable      // 접두사 위치 오류
SelectableMissileTurret        // 언더스코어 누락
selectable_Hull_Armor          // 대소문자 오류 (S 대문자 필수)
```

### 네이밍 규칙 상세

| 요소 | 규칙 | 예시 |
|---|---|---|
| 접두사 | `Selectable_` (대문자 S) | `Selectable_` |
| 구분자 | 언더스코어 `_` | `Missile_Turret` |
| 단어 | 각 단어 첫 글자 대문자 | `Fire_Control_System` |
| 공백 | 사용 금지 (언더스코어로 대체) | `Hull_Armor` |


## 3. 동작 방식

### 시각적 데모

<img src="https://github.com/user-attachments/assets/f34c11a1-3f2c-4478-a4be-87ae95adf987" width="800" alt="Selectable 컴포넌트 선택 UI">

### 동작 영상

https://github.com/user-attachments/assets/590ddcd6-8603-48fc-8338-72614faef626

### 기능 설명

1. **자동 인식**: 앱 시작 시 `Selectable_` 접두사를 가진 모든 Entity 자동 탐색
2. **UI 생성**: 각 컴포넌트를 토글 가능한 리스트로 자동 표시
3. **가시성 제어**: 토글 ON/OFF로 해당 컴포넌트 표시/숨김
4. **실시간 반영**: 변경사항 즉시 적용 (애니메이션 없음)


## 4. 구현 상세

### 시스템 구조

```
K2 전차 모델
├── Selectable_Missile_Turret     → UI 토글 생성 ✅
├── Selectable_Hull_Armor          → UI 토글 생성 ✅
├── Selectable_Engine_Block        → UI 토글 생성 ✅
├── Base_Frame                     → 제외 (접두사 없음)
└── Internal_Wiring                → 제외 (접두사 없음)
```

### 처리 흐름

```
1. 앱 시작
   ↓
2. Entity 트리 순회
   ↓
3. "Selectable_" 접두사 검사
   ↓
4. 매칭되는 Entity를 배열에 저장
   ↓
5. UI 리스트 동적 생성
   ↓
6. 사용자 토글 입력 대기
   ↓
7. isEnabled 프로퍼티 제어
```

## 5. 모델 제작 가이드

### SSK 팀 체크리스트

- [ ] 선택 가능 부품 리스트 확정
- [ ] 각 부품에 `Selectable_` 접두사 적용
- [ ] 네이밍 규칙 준수 확인 (언더스코어, 대문자)
- [ ] Reality Composer Pro에서 계층 구조 확인
- [ ] 테스트 빌드 후 UI 리스트 생성 검증

### 주의사항

⚠️ **접두사 변경 불가**: 런타임에 하드코딩되어 있음  
⚠️ **계층 구조 무관**: Entity가 어디 있든 접두사만 있으면 인식  
⚠️ **중복 방지**: 동일한 이름의 Selectable Entity 금지
