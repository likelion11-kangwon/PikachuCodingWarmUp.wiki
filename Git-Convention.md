# Commit message 

### 작업태그
|message|설명|
|---|---|
|**Init**|프로젝트 초기 설정|
|**Feat**|새로운 기능 추가, 디자인 변경사항|
|**Fix**|버그 수정|
|**Docs**|문서 추가 및 수정 (README, templates, Assets)|
|**Refactor**|코드 리팩토링 (성능 개선만 해당)|
|**Style**|코드 의미 및 성능에 영향을 주지 않는 수정|
|**Chore**|빌드, 설정 파일 등의 수정|
|**Comment**|주석의 수정|


### Commit message 형태
- `[작업태그] #이슈번호 - 작업내용`
- commit 메세지는 한국어 또는 영어로 작성하며, 영어로 작성 시에는 동사로 시작한다.


### Branch 운영
- main : 웹 배포를 진행한다.
- develop : 개발을 위해 기능 브랜치를 분기하고 병합하는 작업을 여기서 수행한다.
- feat/featureName : 기능 개발을 위해 develop에서 분기하는 브랜치이다. feat/ 뒤에는 작업할 내용을 lowerCamelCase형태로 작성한다. Merge 이후 remote에서 삭제한다.
- bug/bugName : 버그 해결을 위해 develop에서 분기하는 브랜치이다. bug/ 뒤에는 수정한 내용을 lowerCamelCase형태로 작성한다. Merge 이후 remote에서 삭제한다.