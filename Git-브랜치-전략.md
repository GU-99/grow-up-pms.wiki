잠시 틀만 가져오고 빠르게 Git flow으로 수정하겠습니다

## ❓ GitHub Flow를 선택한 이유
- CI/CD에 적합하여 빠른 배포와 피드백 사이클을 지원하므로 웹 애플리케이션에 적합합니다.
- 복잡하지 않고 직관적이어서 이해하고 사용하기 쉽습니다.
- 명시적으로 버전을 관리하는 소프트웨어가 아니므로 Git-Flow 대신 GitHub-Flow를 선택했습니다.

## 📋 브랜치 전략

```mermaid
%%{init: { 'theme': 'base' } }%%
    gitGraph
       commit
       branch hotfix/search
       checkout hotfix/search
       commit id: "Fixed search filter"
       checkout main
       merge hotfix/search
       branch feat/matching
       checkout feat/matching
       commit id: "Implemented matching algorithm"
       commit id: "Improved matching accuracy"
       commit id: "Add match scoring system"
       checkout main
       merge feat/matching

```

| 브랜치 유형       | 설명                                                                                                                                          |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **main**   | 🏷 항상 배포 가능한 상태 유지 <br> 🚫 직접 커밋 금지 <br> ✅ Pull Request 통해 병합                                                           |
| **feat**   | 🌿 새로운 기능, 버그 수정, 문서 업데이트 시 main에서 분기 <br> 📛 명확한 브랜치 이름 사용 (`feat/implement-logging`, `feat/user-authentication`)                 |
| **hotfix** | 🛠 긴급한 버그 수정 시 main에서 분기 <br> 📛 명확한 브랜치 이름 사용 (`hotfix/fix-search-filter`, `hotfix/patch-security-issue`)                         |