## **Git Commit Message Rule**

### **Format:  < type > commit message(최대한 자세하게, 한글로)**

- **feat** : 새로운 기능에 대한 커밋
- **fix** : 버그 수정에 대한 커밋
- **build** : 빌드 관련 파일 수정에 대한 커밋
- **chore** : 그 외 자잘한 수정에 대한 커밋
- **ci** : CI관련 설정 수정에 대한 커밋
- **cd** : CD관련 설정 수정에 대한 커밋
- **docs** : 문서 수정에 대한 커밋
- **style** : 코드 스타일 혹은 포맷 등에 관 한 커밋
- **refactor** : 코드 리팩토링에 대한 커밋
- **test** : 테스트 코드 수정에 대한 커밋


## Git-Flow 전략 / 브랜치 구조

- master: 라이브 서버에 제품으로 출시되는 브랜치.
- dev : 다음 출시 버전을 대비하여개발하는 브랜치.
- feat :추가 기능 개발 브랜치. develop 브랜치에 들어간다.
- hotfix: master 브랜치에서 발생한 버그를 수정하는 브랜치.
![깃flow](https://user-images.githubusercontent.com/89531122/192068288-78cc8ac7-e2a3-4574-8159-5ed5a67ba733.png)