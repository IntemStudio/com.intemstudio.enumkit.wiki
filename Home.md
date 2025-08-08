# EnumKit 위키 (Home)

> Unity에서 **많은 enum**을 안전하고 유연하게 관리하기 위한 UPM 패키지 — `com.intemstudio.enumkit`  

---

## 무엇을 해결하나요?
- **이름 변경/중간 삽입**으로 인한 세이브·프리팹 깨짐 최소화
- 인스펙터에서 **문자열 필드를 enum 드롭다운처럼** 안전하게 선택
- **별칭(Alias)** 으로 구키→신키 마이그레이션 지원
- **ID(int) 직렬화**로 저장/네트워크 안정성 확보
- 프리빌드/CI 단계에서 **일관성 체크**(중복 ID, 누락, Deprecated 사용 등)

---

## 주요 기능
- **`EnumEx`** : 문자열 ↔ enum **안전 변환**(Trim, 대소문자 무시, Alias, 실패 시 기존값 유지)
- **`EnumAlias<T>`** : **오타/리네임 흡수**용 별칭 테이블
- **`[EnumString(typeof(MyEnum))]` + Drawer** : **문자열 필드 인스펙터 드롭다운**
- **`EnumSerializer`** : **ID(int) 기반** 직렬화/역직렬화 헬퍼
- **Consistency Check 스텁** : **CI/프리빌드 검사** 확장 포인트

---

## 빠른 시작
- 설치: [Installation](Installation)
- 5분 가이드: [Getting-Started](Getting-Started)
- 개념/설계: [Concepts](Concepts)

---

## 문서 목차
- [Installation](Installation) — UPM 설치 방법(Git URL/로컬)
- [Getting-Started](Getting-Started) — 5분 가이드(문자열→enum, Alias, 직렬화)
- [Concepts](Concepts) — 설계 원칙(ID 불변, OnValidate, 메타 테이블)
- [Runtime-API](Runtime-API) — `EnumEx`, `EnumAlias<T>`, `EnumSerializer`
- [Editor-Tools](Editor-Tools) — `[EnumString]` 드로워, OnValidate 패턴
- [Enum-Alias](Enum-Alias) — 별칭(Alias) 베스트 프랙티스
- [OnValidate-Patterns](OnValidate-Patterns) — 안전 패턴 모음(변경 감지/로그 스팸 방지)
- [Serialization](Serialization) — 저장/네트워크 가이드(ID 중심)
- [Meta-Table](Meta-Table) — 표시/단위/계층/Deprecated 메타 예시
- [CI-Checks](CI-Checks) — 중복 ID/별칭 누락/Deprecated 사용 검사 아이디어
- [Migration-Guide](Migration-Guide) — 기존 프로젝트 이관 가이드
- [Recipes](Recipes) — 공통 별칭 등록기/표시 포맷/프리빌드 버튼
- [Troubleshooting-FAQ](Troubleshooting-FAQ) — 자주 묻는 질문
- [Contributing](Contributing) — 기여 가이드
- [Roadmap](Roadmap) — 로드맵
- [Changelog](Changelog) — 변경 로그

---

## 요구 사항
- Unity 2021.3 이상 권장
- 에디터 기능 사용 시 `IntemStudio.EnumKit.Editor` 어셈블리 필요

---

## 라이선스
- 권장: MIT (공용/프로덕션 패키지에 무난)

---

## 현재 버전
- `v0.1.0` — 초기 공개(문자열↔enum 변환, Alias, 인스펙터 드로워, ID 직렬화, 검사 스텁). 자세한 내용은 [Changelog](Changelog).
