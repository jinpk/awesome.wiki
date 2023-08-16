- `main`: dev stage
- `release-${}`: production merge 전 통합테스트 환경
- `production`: production stage (versioning tag branch 함께 생성) 

1. `main` branch에서 작업 시작.
2. PR전 `main` branch pulling
3. release 수정은 release 로 PR 요청
4. production hotfix도 production > release-${versioning} branch에서 관리

```
{name}/{task}
ex)
jinpark/impl-account-api
jinpark/add-account-ui
```