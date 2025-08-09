## EnumKit Home

Unity용 Enum 관리 툴킷. 문자열↔열거형 변환, 인스펙터 드롭다운, 선택적 별칭/직렬화를 제공합니다. UPM 패키지 형태로 배포됩니다.

### 설치
- Package Manager → Add package from git URL
  - `https://github.com/<ORG>/com.intemstudio.enumkit.git#v0.1.0`
- 설치 후, Package Manager → EnumKit → Samples → Import로 샘플을 가져올 수 있습니다.

### 주요 기능
- **문자열 단일 소스(SSOT)**: 인스펙터에는 string만 노출, enum은 내부 캐시로만 사용
- **드로어 바인딩**: `[EnumString(typeof(MyEnum), nameof(_myEnum))]`로 형제 enum 필드 자동 동기화
- **변환 유틸**: `EnumEx.ConvertTo(ref enumVar, stringValue)` — Trim/대소문자무시/숫자시작 차단/IsDefined/실패 시 기존값 유지
- **별칭(선택)**: `EnumAlias<T>.Global` — 라이브 데이터 교정·마이그레이션용
- **직렬화(선택)**: `EnumSerializer.WriteInt/ReadInt` — int 기반 저장/복원

### 퀵스타트
```csharp
using UnityEngine;
using IntemStudio.EnumKit;

public sealed class Example : MonoBehaviour
{
    public enum Stat { None, Health, Mana, Chilled }

    // 인스펙터는 문자열만 → 선택 시 _stat이 자동으로 동기화됩니다.
    [EnumString(typeof(Stat), nameof(_stat))]
    public string statName = nameof(Stat.Health);

    [HideInInspector, SerializeField]
    private Stat _stat;

    // (선택) 라이브 데이터 교정 시 별칭을 임시 등록
    // EnumAlias<Stat>.Global.Add("Chiled", nameof(Stat.Chilled));
}
```

### 권장 운용
- **설정/JSON/에디터 작업**: 문자열만 저장. 필요 시 런타임에서 `EnumEx.ConvertTo`로 캐시 갱신
- **바이너리/네트워크**: 정말 필요할 때만 int 직렬화 사용(멤버 값 명시 고정 권장)
- 문자열과 정수 동시 저장은 지양(불일치 위험). 반드시 하나만 단일 소스로 사용

### 샘플
- `Samples~/EnumKitDemo/EnumKitDemo.cs`
  - 문자열 SSOT + 드로어 바인딩 최소 예제
  - 컨텍스트 메뉴: `EnumKit/Log Current State`로 확인
  - (선택) 별칭 예시 컨텍스트 메뉴: `EnumKit/Register Aliases (Example)`

### 에디터 도구
- 상단 메뉴: `Tools/EnumKit/Run Basic Consistency Check` (간단 설치 확인용 Dialog)

### 트러블슈팅
- **EnumStringAttribute를 찾을 수 없음**
  - 스크립트 상단에 `using IntemStudio.EnumKit;`
  - 사용하는 asmdef → References에 `IntemStudio.EnumKit` 추가
  - 런타임 asmdef가 Editor에서 제외되지 않았는지 확인
  - Reimport 또는 에디터 재시작
- **enum 멤버 추가/순서 변경 후 값 유지 문제**
  - 문자열 SSOT + 드로어 바인딩이면 자동 재매핑됨(문자열을 진실로 유지)

### 변경 이력/라이선스
- **버전**: v0.1.0
- **라이선스**: MIT (`LICENSE` 참고)
- **변경 이력**: `CHANGELOG.md` 참고

### 관련 문서
- **Runtime-API**: `EnumEx`, `EnumAlias`, `EnumStringAttribute`, `EnumSerializer` 시그니처와 예제
- **Editor-Guide**: 드로어 동작, asmdef 설정, 에디터 메뉴
- **Design-Notes**: 문자열 SSOT 철학, 별칭·마이그레이션 전략