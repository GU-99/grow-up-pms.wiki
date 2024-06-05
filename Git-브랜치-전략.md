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
       branch bugfix order: 4
       commit
       checkout develop
       merge bugfix
       checkout main
       merge develop
```

| 브랜치 유형   | 역할           | 규칙                             | 설명                                                                                          |
|---------------|----------------|----------------------------------|---------------------------------------------------------------------------------------------|
| **main**      | 주요 브랜치    | 삭제 불가                         | 서버에 배포되는 브랜치. 항상 배포 가능한 상태를 유지합니다. 직접 커밋 금지, Pull Request를 통해서만 병합됩니다.                                                             |
| **develop**   | 개발 브랜치    | 삭제 불가                         | 새로운 기능 개발과 버그 수정을 위한 기본 브랜치. 모든 기능 브랜치와 버그 수정 브랜치가 이곳에 병합됩니다.                                        |
| **feature**   | 기능 개발      | develop에 병합 후 삭제            | 새로운 기능을 개발하는 브랜치. 이슈 번호와 관련된 작업을 포함합니다. `feature/{작업이름}-{이슈번호}` 형식을 사용하며, 작업이름은 `kebab-case`로 작성합니다. 예: `feature/social-123` |
| **hotfix**    | 긴급 수정      | develop과 main에 병합 후 삭제     | 서버에 배포된 코드에서 발생한 긴급 버그를 수정하는 브랜치. `hotfix/{작업이름}-{이슈번호}` 형식을 사용하며, 작업이름은 `kebab-case`로 작성합니다. 예: `hotfix/social-123` |