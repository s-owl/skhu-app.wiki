# 코드 작성하고 커밋 생성하기

## 브랜치 분기하기
작업을 하기 앞서, 먼저 브랜치 분기를 합니다. 브랜치를 나누는 목적은 아래와 같습니다.
- 별도의 브랜치에서 작업을 하여, 추후 리모트 저장소에 올릴 때 다른 사람의 작업물과의 충돌을 방지하기 위해
- 목적에 따른 브랜치를 따로 나눠 관리하기 위해
  - 배포 목적, 배포 전 검수 목적, 작업 목적 등 용도에 따라 다른 브랜치에서 관리합니다.
  - 배포 목적 브랜치에 코드를 올리기 전 미리 검수를 하는 목적도 있습니다.

작업 유형에 따라 다음과 같이 분기합니다.

- 일반적인 기능 작업 브랜치
  - feature 브랜치 : develop 에서 `feature/(작업 이름)` 형식의 이름으로 분기
```bash
git checkout develop
git checkout -b feature/timetable
```

- 버그 수정 브랜치
  - hotfix 브랜치 : master 에서 `hotfix/(작업 이름)` 형식의 이름으로 분기
```
git checkout master
git checkout -b hotfix/neterr
```
