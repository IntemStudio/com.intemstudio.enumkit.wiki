# Getting-Started

> 5분 만에 EnumKit의 핵심(문자열↔enum 변환, 별칭, 직렬화)을 적용해 봅니다.  
> 설치가 아직이라면 먼저 [Installation](Installation)을 보세요.

---

## 1) 데모용 enum과 컴포넌트 만들기

아래 예시는 **문자열 필드**를 인스펙터에서 선택하고, `OnValidate`에서 **안전하게 enum으로 동기화**합니다.

```csharp
using UnityEngine;
using IntemStudio.EnumKit; // EnumEx, EnumAlias<T>, EnumStringAttribute, EnumSerializer

public enum StatNames
{
    None,
    Strength,
    MaxHP,
    Armor
}

public class EnumKitDemo : MonoBehaviour
{
    // ① 인스펙터에서 문자열을 enum 드롭다운처럼 고르게 해줍니다.
    [EnumString(typeof(StatNames))]
    public string StatNameAsString = "Strength";

    // ② 런타임에서 타입 안정성 있게 사용할 실제 enum 값
    public StatNames StatName;

#if UNITY_EDITOR
    // OnValidate 스팸 방지용 캐시
    [SerializeField] private string _lastApplied;
#endif

    private void OnValidate()
    {
#if UNITY_EDITOR
        if (_lastApplied == StatNameAsString) return;
#endif
        // ③ 문자열 → enum 안전 변환 (Trim/대소문자 무시/Alias 적용, 실패 시 기존값 유지)
        if (EnumEx.ConvertTo(ref StatName, StatNameAsString))
        {
#if UNITY_EDITOR
            _lastApplied = StatNameAsString;
#endif
        }
    }
}
```

**포인트**
- 인스펙터는 여전히 `string`이므로 **세이브 호환/중간 삽입**에 유리합니다.
- 런타임에서는 `enum`을 사용하므로 **스위치/최적화**가 쉽습니다.

---

## 2) 별칭(Alias)으로 오타·리네이밍 흡수

과거 세이브/프리팹에 남아있는 **구키를 자동 교정**합니다.

```csharp
using IntemStudio.EnumKit;

public static class EnumAliasesBootstrap
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void Init()
    {
        // "Stength" → "Strength" 오타 수습
        EnumAlias<StatNames>.Add("Stength", "Strength");

        // 이전 프로젝트에서 쓰던 키를 새 이름으로 이행
        EnumAlias<StatNames>.Add("Vitality", "MaxHP");
    }
}
```

> 에디터 전용 초기화가 편하면 `[InitializeOnLoad]`를 사용해도 됩니다.

---

## 3) 직렬화(저장/네트워크) — ID(int) 기반

저장은 **정수 ID**가 안정적입니다. 필요하다면 사람이 읽기 쉬운 **보조 문자열**을 함께 남겨도 됩니다.

```csharp
using System.IO;
using IntemStudio.EnumKit;

public static class SaveExample
{
    public static void Write(BinaryWriter bw, StatNames stat)
    {
        // 정수 ID로 기록
        EnumSerializer.WriteInt(bw, stat);
    }

    public static StatNames Read(BinaryReader br)
    {
        // 정수 ID에서 복원
        return EnumSerializer.ReadInt<StatNames>(br);
    }
}
```

JSON을 쓸 경우(예시):

```json
{
  "id": 1,
  "name": "Strength",
  "value": 10
}
```

로드 시에는 **id 우선**, 없으면 `EnumEx`로 `name`을 변환하세요.

---

## 4) 체크리스트 (실무 팁)

- **OnValidate 실패 시 기존값 유지**가 기본입니다. (값이 `default`로 덮이지 않음)
- **닫히지 않은 코드 블록**은 위키 렌더링을 망칩니다. 항상 펜스를 닫고, 다음 줄에 **빈 줄**을 두세요.
- 에디터 성능을 위해 **변경 감지 캐시**(`_lastApplied`)를 쓰세요.
- 프로젝트 전역 별칭은 **한 곳에서 등록**하고(CI로 누락 검사), 신규 키는 위키/시트에 즉시 반영하세요.

---

## 5) 다음으로

- 개념/설계 원칙: [Concepts](Concepts)  
- 런타임 API 상세: [Runtime-API](Runtime-API)  
- 에디터 툴/패턴: [Editor-Tools](Editor-Tools)
