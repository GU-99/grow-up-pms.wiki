잠시 틀만 가져오고 빠르게 Git flow으로 수정하겠습니다

## ❓ Git Flow를 선택한 이유
- 명확한 브랜치 구조와 릴리스 관리로 안정적이고 예측 가능한 배포가 가능합니다.
- 복잡한 프로젝트에서도 체계적으로 관리할 수 있어 협업 시 코드 품질을 유지하기에 용이하다고 생각했습니다.

## 📋 브랜치 전략

```mermaid
%%{init: { 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel': false } } }%%
    gitGraph
       commit
       branch develop order: 2
       commit
       commit
       checkout main
       merge develop
       branch hotfix order: 1
       commit
       checkout main
       merge hotfix
       checkout develop
       merge hotfix
       branch feature order: 3
       commit
       commit
       commit
       checkout develop
       merge feature
       checkout main
       checkout develop
       branch fix order: 4
       commit
       checkout develop
       merge fix
       checkout main
       merge develop
```

| 브랜치 유형       | 설명                                                                                                                                          |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **main**   | 🏷 항상 배포 가능한 상태 유지 <br> 🚫 직접 커밋 금지 <br> ✅ Pull Request 통해 병합                                                           |
| **develop**| 💻 다음 릴리스를 위한 개발 작업을 포함 <br> 🌿 기능 및 버그 수정 브랜치의 베이스                                                              |
| **feature**| 🌿 새로운 기능 개발 시 develop에서 분기 <br> 📛 명확한 브랜치 이름 사용 (`feature/implement-logging`, `feature/user-authentication`)            |
| **bugfix** | 🐛 버그 수정 시 develop에서 분기 <br> 📛 명확한 브랜치 이름 사용 (`bugfix/fix-minor-issue`, `bugfix/address-ui-bug`)                          |
| **hotfix** | 🛠 긴급한 버그 수정 시 main에서 분기 <br> 📛 명확한 브랜치 이름 사용 (`hotfix/fix-search-filter`, `hotfix/patch-security-issue`)               |