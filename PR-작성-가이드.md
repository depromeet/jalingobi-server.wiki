## 🚀 PR

### 제목
> [prefix] 해결한 이슈 내용

#### prefix
```
feat : 새로운 기능 추가
fix : 버그 수정
docs : 문서 관련
style : 스타일 변경 (포매팅 수정, 들여쓰기 추가, …)
refactor : 코드 리팩토링
test : 테스트 관련 코드
build : 빌드 관련 파일 수정
ci : CI 설정 파일 수정
perf : 성능 개선
chore : 그 외 자잘한 수정
```

### .github/pull_request_template.md

```
## 개요
- close #issueNumber

## 작업사항
- 내용을 적어주세요.

## 변경로직
- 내용을 적어주세요.
```

### .github/CODEOWNERS
```
# 모든 파일에 특정 리뷰어를 지정하고 싶다면
* @리뷰어ID

# *.js 파일에만 특정 리뷰어를 지정하고 싶다면
*.js @리뷰어ID

# 여러 명
* @리뷰어ID @리뷰어ID
```

### .github/auto_assign.yml
```
# Set to true to add assignees to pull requests
addAssignees: author
```