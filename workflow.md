# Git flow

![image](https://user-images.githubusercontent.com/28294925/151309584-00f533b6-dbbe-42f2-bdd2-f3004f54aea4.png)

[여기](https://subicura.com/git/guide/github-flow.html#github-flow-%E1%84%87%E1%85%A1%E1%86%BC%E1%84%89%E1%85%B5%E1%86%A8) 를 참고했습니다.

## 핵심 규칙

1. 기능 추가 & 리팩토링을 원할 때에는 develop에서 feature 브랜치를 생성한 뒤, 브랜치에 원하는 변경사항을 만든 후 pull request를 보낸다.
2. pull request를 보낸 후에는 x인 이상의 리뷰를 받은 뒤 develop에 머지한다.
3. 모든 수정이 끝난 후, main 브랜치에는 오류 없이 정상적으로 동작하는(하얀 화면이 나오지 않는) develop 브랜치를 머지하도록 한다.


## 브랜치 생성 후 머지까지 과정

### 1. github repo에서 브랜치 만들기

![image](https://user-images.githubusercontent.com/28294925/151286356-f196b6bd-d879-4ace-81e4-7364fd0ea253.png)

<br>

repo 좌측 상단의 **main** 버튼을 눌러, 원하는 브랜치 이름을 작성합니다.

<br>

```warn
브랜치 이름은 feature/(만들고자 하는 변경점) 형식으로 작성합니다.

Good👍: feature/add-slider-component, feature/refactor-util-functions

Bad👎: branch1, anfdiv, someBranch
```

<br>

![image](https://user-images.githubusercontent.com/28294925/151288018-89992562-395b-4759-aa2c-028a4e29bdab.png)

<br>

create branch를 누르면 브랜치가 생성됩니다.

<br>

### 2. 만든 브랜치 local로 불러오기

git clone (repo 주소) 를 하면 main 브랜치만 클론되는 걸 확인할 수 있습니다. pull을 사용해도 마찬가지입니다. repo에 만든 브랜치를 가져오려면 아래의 명령어를 사용해야 합니다

```git
git branch -r // 현재 repo에 존재하는 브랜치들을 보여 줍니다.
git checkout -t origin/(브랜치 이름) // repo에서 (브랜치 이름) 에 해당하는 브랜치를 local로 가져온 뒤, 해당 브랜치로 checkout합니다.

git remote update // 간혹 fatal: Cannot update paths and switch to branch 'feature/rename' at the same time. 에러가 표시될 때 사용하는 명령어입니다.  
```

### 3. 원하는 변경사항 만들기

[커밋 컨벤션](https://github.com/team-tyranno/template_and_convention/wiki/%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98)을 지키며 가져온 브랜치에 변경사항을 작성합니다.

### 4. 만든 브랜치에 변경사항 푸시하고, pull request 보내기

![image](https://user-images.githubusercontent.com/28294925/151290941-5cfbb712-2828-4c15-8343-70561daefe80.png)

<br>

변경사항 작성을 완료했다면, git push origin (브랜치이름) 을 통해 커밋한 내역을 브랜치에 푸시합니다.

<br>

![image](https://user-images.githubusercontent.com/28294925/151291348-1a32d38d-d85f-436c-a523-af9200fb0946.png)

<br>

repo에 돌아가 보면, 상단에 pull request 버튼이 생성되어 있습니다. 

<br>

![image](https://user-images.githubusercontent.com/28294925/151291664-9e5f0472-bd18-436c-83fa-cc11f4b43ee8.png)

<br>

버튼을 누르면 pull request를 만들 수 있습니다. 

```warn
가급적이면 만든 변경점을 간략하게 설명해 주세요!
```

### 5. 리뷰 받으면서 수정할 사항 있으면 수정하기

![image](https://user-images.githubusercontent.com/28294925/151292044-def6e6e2-3069-4345-ab90-c8e9125ea669.png)

<br>

conflict가 없어도 바로 머지하지 말고, 팀원들의 리뷰를 기다려 주세요! 리뷰를 읽고 추가적인 변경사항을 브랜치에 푸시하는 것도 가능합니다.

### 6. main에 브랜치 머지하기

![image](https://user-images.githubusercontent.com/28294925/151292791-d569b7ad-095e-439f-a366-e13ece7a254b.png)

<br>

conflict가 없다면, merge pull request 버튼이 초록색으로 표시됩니다. 버튼을 누르시면 브랜치에서 만들었던 변경사항들이 전부 main에 반영됩니다. 

### 7. 머지가 끝난 브랜치는 삭제하기

이미 머지가 끝난 브랜치에 실수로 추가적으로 작업을 하는 일을 막을 수 있도록, 6단계까지 모두 진행한 브랜치는 삭제합니다.

<br>

![image](https://user-images.githubusercontent.com/28294925/151292461-00a7c4be-5014-4511-bd4b-eb18c80ae6f8.png)

<br>

pull request가 끝난 뒤 생성되는 'delete branch' 버튼을 클릭하시면 됩니다.

<br>

![image](https://user-images.githubusercontent.com/28294925/151288675-61ade4aa-0458-4768-b6bb-53c502d6210c.png)

<br>

repo 메인 화면에서 삭제하는 것도 가능합니다. 위 사진에 표시된 버튼을 누른 뒤,

<br>

![image](https://user-images.githubusercontent.com/28294925/151288834-9223a334-03ce-480c-b924-e4fd27a82b28.png)

<br>

빨간 휴지통 버튼을 누르면 브랜치가 삭제됩니다. 

<br>

```warn
pull request 기록은 브랜치를 삭제해도 남아 있으므로 필요하다면 삭제한 브랜치를 복구할 수 있습니다. 안심하고 삭제하세요!
```