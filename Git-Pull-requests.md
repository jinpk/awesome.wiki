1. PR은 Commit의 집합으로 업무 단위로 요청해 주세요. (회원가입 퍼블리싱, 회원가입 API 연동, Domain 설계, User domain interface 설계 등)

2. Reviewer가 해당 PR을 파악할 수 있어야 합니다. 

3. 설계와 구현의 분리를 명확히 해주세요.

4. production의 버그 수정을 제외하고 source 및 target branch는 `main` 입니다.

5. PR 제출 전 `main`에서 Pull 해서 코드 최신화 및 Conflict가 있다면 담당자와 수정 후 PR해 주세요.

6. 가능한 daily 업무 단위로 PR을 마감 전 제출해 주시고 익일 오전 Review 반영 후 Merge