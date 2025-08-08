# Installation

EnumKit 은 UPM 패키지입니다. 아래 방법 중 하나로 설치하세요.

---

## 1) Git URL로 설치 (권장)

1. Unity 메뉴 → **Window ▸ Package Manager**
2. **Add package from git URL…** 선택
3. 아래 URL 형식으로 입력 후 Add:

```
https://github.com/ORG/com.intemstudio.enumkit.git#v0.1.0
```

- `ORG`를 실제 깃허브 조직/계정으로 바꾸세요.  
- `#v0.1.0`은 태그 기준 설치입니다. 최신 태그로 대체 가능합니다.  
- 브랜치 기준 설치도 가능: `...enumkit.git#main`

> **태그 만들기 (예시)**
> ```bash
> git tag v0.1.0
> git push origin v0.1.0
> ```

---

## 2) 로컬 디스크에서 설치

1. 리포지토리를 클론하거나 ZIP 해제  
2. Package Manager → **Add package from disk…**  
3. `Packages/com.intemstudio.enumkit/package.json` 선택

---

## 3) Scoped Registry (선택)

사내 레지스트리를 운영한다면 `Packages/manifest.json`에 등록 후 이름으로 설치할 수 있습니다.

```json
{
  "scopedRegistries": [
    {
      "name": "IntemStudio",
      "url": "https://registry.npmjs.org",
      "scopes": ["com.intemstudio"]
    }
  ],
  "dependencies": {
    "com.intemstudio.enumkit": "0.1.0"
  }
}
```

> 사설 레지스트리를 사용한다면 `url`을 해당 레지스트리 주소로 교체하세요.

---

## 4) 설치 확인

- **Packages/EnumKit** 항목이 보이면 정상입니다.  
- 다음 네임스페이스/타입을 사용할 수 있어야 합니다:
  - `EnumEx` (문자열↔enum 변환)
  - `EnumAlias<T>` (별칭 매핑)
  - `EnumStringAttribute` (문자열 필드 드롭다운)
  - `EnumSerializer` (ID 직렬화)

---

## 요구 사항

- Unity **2021.3+ 권장**  
- 에디터 확장 사용 시 **IntemStudio.EnumKit.Editor** 어셈블리 필요

---

## 트러블슈팅

- **Git URL 인식 실패**
  - Git LFS/서브모듈 사용 시 권한 확인
  - 회사 프록시/방화벽 환경에서 Git over HTTPS 허용 필요
- **태그 버전 설치가 안 됨**
  - `git tag -l`로 로컬 태그 확인
  - `git push origin --tags`로 원격 태그 푸시
- **컴파일 에러(이름 충돌)**
  - 기존 프로젝트에 같은 이름의 타입이 있는지 확인
  - asmdef 분리(`IntemStudio.EnumKit`, `IntemStudio.EnumKit.Editor`)를 유지
