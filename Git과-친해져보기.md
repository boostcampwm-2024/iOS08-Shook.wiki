# 🧑🏻‍💻 Git과 친해져보기

### 1. `reflog`
- 지난번에 `git reset --hard HEAD~1` 라는 무시무시한 명령을 하면서 만약 이상황에서 실수를 하게 된다면 돌릴 수있는 방법이 없을까 해서 찾아보았습니다.

#### 로컬은 모든것을 알고있다.
- `git` 작업을 하면 `commit`, `reset`, `rebase`, `merge`, `cherrypick` 등을 통해 HEAD 포인터를 변경하는 어떠한 작업을 하게 될 것입니다.
- 어떠한 작업을 하다가 실수하고 망가졌을때, 도저히 방법이 안나오고 모든것이 꼬여버렸다? 이방법을 추천드립니다. (원격에 있으면 팀원들의 도움을 반드시 요청하셔야 합니다... 어떤게 변경되는지 팀원들이 알아야 하므로...)
- 로컬에서는 당신이 한 모든 일을 알고있습니다...!

#### reflog 실습해보기
- 아래와 같이 테스트를 위해 저희의 `develop` 브랜치에서 `git_practice` 를 분기해 보겠습니다.

<img width="800" src="https://github.com/user-attachments/assets/47d25b10-bc5c-4fd8-9316-4e6ac1af4636">

- 간단하게 커밋들을 해보겠습니다. 간단한 파일을 만들어서 수정하고 삭제했습니다.

<img width="800" src="https://github.com/user-attachments/assets/eea76adb-a1d5-483f-b2c1-b9e59f13805b">

- 아뿔사...! 수정되면 안되는 무언가가(?) 들어간 것 같습니다...! 급한 마음에 호다닥 `git reset --hard HEAD~3` 을 해줍니다.

<img width="800" alt="스크린샷 2024-11-23 13 11 14" src="https://github.com/user-attachments/assets/484efd69-77e4-4818-a90e-83c827672cd4">

- 휴 다시 돌아왔네요...

<img width="800" alt="스크린샷 2024-11-23 13 11 23" src="https://github.com/user-attachments/assets/3911ef49-9dee-4d8a-8a4e-7ee7c8f965ff">

- 헐 👀 없애버린 커밋에 내가 엄청 열심히 작업한게 있었어요..! 이를 어쩌죠...? 다시 작업해야 하나요...?
- 이럴때 `reflog` 를 사용하면 됩니다! 😊

- `git reflog` 를 치게되면 아래와 같이 로컬에서 한 모든작업이 나옵니다.
- `git reflog show HEAD` 의 명령어가 생략된 것이라고 합니다.
- 만약 특정 브랜치의 작업만 보고싶으면 `git reflog {브랜치명}` 을 입력해주시면 됩니다.

<img width="800" src="https://github.com/user-attachments/assets/a5539882-4cc5-4b62-850c-d99c6567041c">

- 제가 `reset --HARD~3` 한 부분도 다 보이네요. 커밋도 보이고 모든게 다 보이는군요.
- `HEAD@{n}`은 가장 최근에 한 작업순으로 0부터 표시됩니다.

- 다시 돌리려면 `git reset --hard` 를 사용하면 됩니다. `head`의 `index`를 활용하거나 `head`의 아이디를 활용하면 되겠군요.

```zsh
git reset --hard HEAD@{1}
git reset --hard 46a672d
```

- 추가로 깃은 위험한 명령을 수행하기 전의 commit 아이디를 `.git/ORIG_HEAD`에 기록한다고 합니다.
- 방금 한것을 삭제하려면 `reflog`로 볼 필요 없이 간단하게 `git --reset hard HEAD@{1}` 를 하거나 `git reset --hard ORIG_HEAD` 를 하면 되겠군요.

<img width="800" src="https://github.com/user-attachments/assets/84d9e458-fe93-4faa-82c1-17e29590143d">

- 다시 삭제 시점으로 돌아왔네요.

<img width="800" src="https://github.com/user-attachments/assets/f0a89a28-b9eb-410a-8095-9ed6f8369f03">

- 이것마저 `git reflog`로 확인할 수 있습니다.

<img width="800" src="https://github.com/user-attachments/assets/0ccd5f1a-eaed-4db2-842d-586e43108f05">

- 왔다리 갔다리 가능합니다~

<img width="800" src="https://github.com/user-attachments/assets/29f8135b-e16a-437e-b461-50ecf6cf44f2">

#### 두줄요약
- 위험하다 싶으면 `git reflog`를 쳐본다
- 해당 id로 `git reset --hard` 한다.
