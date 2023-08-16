# Message Conversation 

```bash
git add . 
git commit -m '{Type}: {Subject}'
// ex) feat: Impl account page api, fix: Invalid form check etc...

# Monorepo
`{Type}({Package}): {Subject}`
// ex) feat(blog): Add blog page, feat(core): Design user entities etc...
```

- 개발전 명확한 Task 분리 후 Task 단위로 커밋 

- 커밋에 포함된 코드 변경은 Subject에 관련이 있는 변경만 포함

- 커밋 전 lint, format 등 코드 정리

## Type

- `feat`: 새로운 기능 추가 

- `fix`: 버그 수정

- `refactor`: Prod 코드 수정 (코드 개선, 변수 이름 변경 등 기능 추가가 아니고 버그 수정이 아닌 모든 Prod 코드 수정)

- `chore`: dependency 추가, dockerfile, package.json 수정 등 config file 수정인 경우

- `style`: 코드 포맷, 재정렬, 들여쓰기 등 Prod 코드 수정이 없는 경우

- `docs`: 문서 수정

- `test`: Test code 관련된 모든 경우 


## Subject

1. 길지 않도록 어떠한 변경이 있었는지 요약

2. 동사를 앞에 쓰며 대문자로 시작

3. 끝에 마침표를 찍지 않음