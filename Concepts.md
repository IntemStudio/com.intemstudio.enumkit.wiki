# Concepts

> EnumKit이 지향하는 **설계 원칙**과 **권장 구조**를 정리합니다.  
> 핵심은 “**이름은 바뀔 수 있다, 식별자는 바꾸지 않는다**”입니다.

---

## 1) 목표와 스코프

- **목표**
  - enum이 많고 자주 바뀌는 Unity 프로젝트에서, **이름 변경/중간 삽입**으로 인한 깨짐을 최소화합니다.
  - 인스펙터 편의(문자열)와 런타임 타입 안정성(enum)을 **안전하게 연결**합니다.
  - 과거 세이브/프리팹을 망치지 않도록 **별칭(Alias)·직렬화·검증 흐름**을 제공합니다.

- **스코프**
  - 런타임 유틸: `EnumEx`, `EnumAlias<T>`, `EnumSerializer`
  - 에디터 UX: `EnumStringAttribute`(+ Drawer)
  - 선택 설계: **ID 고정 enum + 메타 테이블**(표시/단위/계층/Min~Max)

---

## 2) 핵심 원칙

1. **ID 불변(Immutable ID)**  
   - enum을 **정수 값으로 고정**하면, 중간 삽입/이름 변경에도 저장/프리팹이 안전합니다.
2. **이름은 유연(Name is flexible)**  
   - 표시명/로컬라이즈/문구는 외부 **메타 테이블**로 관리합니다.
3. **문자열 ↔ enum 동기화는 한 지점에서(단일 책임)**  
   - 인스펙터 `string` → `OnValidate()`에서 **`EnumEx.ConvertTo`**로 변환합니다.
4. **과거 호환(Backward Compat)**  
   - 구키는 **`EnumAlias<T>`**로 신키에 매핑해 자동 교정합니다.
5. **직렬화는 ID 우선, 이름은 보조**  
   - 저장/네트워크는 **정수 ID**를 기본으로, 필요 시 가독성용 name을 함께 저장합니다.

---

## 3) 권장 구조(요약 그림)

```
[Inspector] string field
      │ (EnumStringAttribute + Drawer)
      ▼
[OnValidate] EnumEx.ConvertTo(ref TEnum, string)
      │ (Trim/대소문자 무시/Alias/정의검사, 실패 시 기존값 유지)
      ▼
[Runtime] enum 사용 (switch, 배열 인덱스, 최적화)
      │
      ├─ 저장/네트워크: EnumSerializer (ID 기반)
      └─ UI/표시: 메타 테이블(표시명/단위/계층) 참조
```

---

## 4) 모델 구성 요소

### 4.1 필수 유틸

- **`EnumEx`**  
  - 문자열 → enum 변환기. `Trim`, 대소문자 무시, `EnumAlias<T>` 적용, `Enum.IsDefined` 확인.  
  - **실패 시 기존값 유지**(default로 덮지 않음).

- **`EnumAlias<T>`**  
  - 구키 → 신키 별칭 매핑. 오타/리네이밍 흡수.

- **`EnumSerializer`**  
  - **ID(int)** 기반 직렬화/역직렬화 헬퍼.

- **`EnumStringAttribute` (+ Drawer)**  
  - 인스펙터에서 **문자열 필드를 enum 드롭다운처럼** 선택.

### 4.2 선택 설계(권장)

- **ID 고정 enum (예: `StatId`)**  
  - 값 대역 예약(100~199 기본, 200~299 공격/속도 …). **값은 영구 고정**, 이름은 필요 시 변경 가능.

- **메타 테이블 (`StatMeta` / `StatDB`)**  
  - 표시명/로컬라이즈 키, 단위(Flat/Percent), 계산 계층(Additive/Multiplicative/Post), Min~Max, Deprecated 여부 등.

- **런타임 컨테이너 (`StatBag`)**  
  - enum ID를 인덱스로 사용하는 **배열 기반** 저장소(딕셔너리보다 빠르고 GC 감소).

---

## 5) 계산 파이프라인(예시 규약)

> 스탯/피해 계산에 일관성을 주기 위해 **계층**을 명시합니다.

1. **Flat**: 기본값/가산치  
2. **Rate(Additive)**: 가산 %  
3. **Amplification(Multiplicative)**: 곱 계층 %  
4. **Post**: 최종 후처리(받는 피해 감소 등)

**공식 예시**

```
Final = (Base + ΣFlat) × (1 + ΣRate) × ∏(1 + Amp) × (1 - PostReduction)
```

> 이 규약은 메타 테이블의 `StatStage`로 고정해 툴/UI/밸런스가 같은 의미로 쓰도록 합니다.

---

## 6) OnValidate 패턴

```csharp
#if UNITY_EDITOR
[SerializeField] private string _lastApplied;
#endif

private void OnValidate()
{
#if UNITY_EDITOR
    if (_lastApplied == MyEnumAsString) return; // 스팸 방지
#endif
    if (EnumEx.ConvertTo(ref MyEnum, MyEnumAsString))
    {
#if UNITY_EDITOR
        _lastApplied = MyEnumAsString;
#endif
    }
}
```

- **변경 감지 캐시**를 두어 리임포트/도메인 리로드 시 에디터 스팸을 줄입니다.
- 실패 시 기존값을 유지하므로 실수로 **default 덮어쓰기**가 일어나지 않습니다.

---

## 7) Alias(별칭) 전략

- 프로젝트 공통 초기화 지점에서 **한 번에 등록**합니다.
- “오타/리네임/구버전 키”를 모아두고, CI에서 **구키 탐지**를 추가해 누락 방지합니다.

```csharp
EnumAlias<MyEnum>.Add("CritRate", "CriticalChanceRate");
EnumAlias<MyEnum>.Add("Chiled", "Chilled");
```

---

## 8) 직렬화 전략

- **권장 포맷:** `id:int` + (선택) `name:string`, `value:float` 등
- 로드 시 규칙:
  1) `id`가 있으면 **id 우선**  
  2) `id`가 없고 `name`만 있으면 `EnumEx`로 변환  
  3) 실패 시 안전 기본값 사용 및 경고 로그

```json
{ "id": 201, "name": "CritChancePct", "value": 12.5 }
```

---

## 9) 조건·컨텐츠 키 관리(폭발 방지)

- `DamageToChilled`, `DamageToBoss` 같은 “조건 결합 enum”이 폭발적으로 늘어나는 경우,  
  **태그/룰 오브젝트**로 분리하는 것이 유지보수에 유리합니다.
  - 예) `TargetTags (Flags enum)`, `DamageRule (ScriptableObject)` 등
  - 계산 시 “대상에 태그가 있는가?”로 판정 → **enum 추가 없이** 데이터로 확장

---

## 10) CI/검증 체크리스트

- **중복 ID/변경 감지**: 릴리스 후 enum 값이 바뀌면 **빌드 실패**
- **메타 누락 검사**: 등록되지 않은 ID가 있는지 검사
- **별칭 누락 검사**: 코드/데이터에 **구키 문자열**이 남아있는지 스캔
- **테스트**:
  - `EnumEx` 변환(공백/대소문자/구키/오타/숫자 시작) 단위 테스트
  - 직렬화 왕복 테스트(버전 업 호환)

---

## 11) 마이그레이션 가이드(요약)

| 상황 | 권장 절차 |
|---|---|
| 문자열 enum만 쓰던 기존 프로젝트 | `EnumStringAttribute` 부여 → `OnValidate`에서 `EnumEx.ConvertTo` → `EnumAlias<T>` 등록 |
| ID(enum 값) 고정 프로젝트에서 이름만 바꾸고 싶음 | **값 유지** + 메타/표시명만 수정(저장/프리팹 안전) |
| 조건별 enum이 폭발 | **태그/룰 오브젝트**로 치환(데이터화) |
| 기 배포된 버전과 저장 호환 | `EnumAlias<T>`로 구키를 신키로 매핑, CI로 누락 검사 |

---

## 12) 안티 패턴(피해야 할 것)

- enum **값을 재사용/변경**(배포 후에는 금지)
- 변환 실패 시 **default로 덮어쓰기**(데이터 손실 위험)
- 여러 곳에서 **제각각 Alias 등록**(한 곳에서 중앙 관리)
- UI 표기/단위를 **코드에 하드코딩**(메타 테이블로 관리)

---

## 13) 예시 스니펫(선택 설계)

```csharp
// ① ID 고정 enum
public enum StatId
{
    None = 0,
    Strength = 101,   // 100~199: 기본
    MaxHP    = 102,
    Armor    = 103,
    CritChancePct = 201, // 200~299: 공격/속도
    HastePct      = 202,
}

// ② 메타 테이블
public enum StatUnit { Flat, Percent }
public enum StatStage { Additive, Multiplicative, Post }

public record StatMeta(string LocKey, StatUnit Unit, StatStage Stage, float? Min=null, float? Max=null, bool Deprecated=false);

public static class StatDB
{
    public static readonly IReadOnlyDictionary<StatId, StatMeta> Meta =
        new Dictionary<StatId, StatMeta> {
            { StatId.Strength,      new("Stat.Strength", StatUnit.Flat,    StatStage.Additive) },
            { StatId.CritChancePct, new("Stat.Crit",     StatUnit.Percent, StatStage.Additive, 0, 100) },
        };
}

// ③ 런타임 컨테이너(배열 기반)
public sealed class StatBag
{
    private readonly float[] _vals = new float[1024];
    public float Get(StatId id) => _vals[(int)id];
    public void Add(StatId id, float v) => _vals[(int)id] += v;
}
```

---

## 14) 용어 정리

- **ID 고정(enum value pinned):** enum의 **정수 값**을 절대 바꾸지 않는 정책  
- **Alias:** 과거 문자열 키를 현재 키로 **매핑**하는 테이블  
- **메타 테이블:** enum 바깥에서 표시/단위/계층/한계/Deprecated 등을 관리하는 **설명 데이터**  
- **Post 계층:** 최종 결과에 적용하는 후처리 보정(예: 받는 피해 감소)

---

## 15) 다음 문서

- 런타임 API 상세: [Runtime-API](Runtime-API)  
- 에디터 도구: [Editor-Tools](Editor-Tools)  
- 마이그레이션: [Migration-Guide](Migration-Guide)
