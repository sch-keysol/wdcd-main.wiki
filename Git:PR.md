PR, Pull-Request는 같은 저장소의 다른 브랜치, 혹은 fork한 저장소에서 작업한 내용을 원본 저장소 혹은 특정 브랜치에 올리는 작업을 뜻합니다.

## 절차

자신이 작업한 저장소의 내용을 반영하고자 하는 원본 저장소에 접근합니다. 이때, 자신이 작업한 저장소는 이전에 fork하여 연결 관계가 있어야 합니다.

![image](https://user-images.githubusercontent.com/7126454/141097920-9613bb92-5fc0-44be-83ab-bdb97fbb31b4.png)

> [예시] 자신의 저장소가 원본 저장소와 연결 관계가 있는지 확인하려면 자신의 저장소 페이지로 가서 (자신의 ID)/(저장소 ID) 밑에 `forked from` 문자열이 있는지 확인하세요.

> 혹은 원본 저장소의 오른쪽 상단 `Fork` 버튼 옆에 숫자를 눌러 `자신의 ID/저장소 ID`로 된 저장소가 목록에 있는지 확인합니다.

![image](https://user-images.githubusercontent.com/7126454/141096953-38a018ec-a93c-4448-a885-45682e57940d.png)

원본 저장소의 Pull Requests 탭을 누르면 나오는 화면에서 `New pull request`를 누릅니다.

![image](https://user-images.githubusercontent.com/7126454/141098434-fc9ae043-641a-4567-8942-7d23b30feee7.png)

Compare Changes 화면에서 각각의 경우에 따라 다르게 할 수 있습니다.

- 원본 저장소 내의 다른 브랜치에서 작업한 내용을 main으로 가져오고자 할 때

1. 위 사진에서 ← compare: main에서 `compare: main`을 누릅니다.
2. 자신이 작업한 브랜치의 이름을 선택합니다.
3. 변경점이 없다면 *There's nothing to change* 메시지가, 변경점이 있다면 특정한 내용이 출력될 것입니다.
4. 변경사항을 반영할 수 있다면 `Able to merge` 메시지가 초록색으로 출력됩니다. 만약 불가하다면 빨간색으로 merge가 불가능하다는 메시지가 출력될 것입니다.
5. 반영이 가능하다고 나타난다면 Create pull request 버튼을 눌러 PR을 생성하는 절차를 진행합니다.

- 원본 저장소와 fork로 연결된 다른 저장소에서 작업한 내용을 main으로 가져올 때

1. 위 사진에서 `compare across fork` 텍스트를 눌러줍니다.
2. `compare: main`이 `head repository : 계정ID/저장소ID`로 바뀌면 head repository 부분을 클릭하여 자신의 저장소를 찾아 눌러줍니다.
3. 변경점이 없다면 *There's nothing to change* 메시지가, 변경점이 있다면 특정한 내용이 출력될 것입니다.
4. 변경사항을 반영할 수 있다면 `Able to merge` 메시지가 초록색으로 출력됩니다. 만약 불가하다면 빨간색으로 merge가 불가능하다는 메시지가 출력될 것입니다.
5. 반영이 가능하다고 나타난다면 Create pull request 버튼을 눌러 PR을 생성하는 절차를 진행합니다.

### PR 생성 화면 설펴보기

![image](https://user-images.githubusercontent.com/7126454/141100120-87c0d3d2-0cdf-4996-a9b7-4e2d0897a816.png)

기본적인 내용은 이슈 트래커를 사용할 때와 비슷합니다. 사진에서 `Update README.md`라고 적힌 영역은 PR의 제목, 그 밑은 마크다운으로 작성 가능한 상세 설명을 말합니다. 그리고 측면은 다음과 같은 뜻입니다.

- Reviewers: 이 PR을 검토할 사람을 말합니다.
- Assignees: 이 PR과 관련된 사람을 명시합니다. 이메일의 참조 기능 정도로 생각하시면 될 것 같습니다.
- Labels: 이 PR이 무엇인지에 대한 내용을 기재합니다. 이슈 트래커에서도 사용하는 것으로, 보통 이 PR이 버그 수정을 목적으로 하는지, 기능 추가를 목적으로 하는지 등의 내용을 간단하게 태그로 나타냅니다. (`bugfix`, `improvement` 등)
- Milestone: 이슈 트래커의 Milestone 탭에서 관리하는 마일스톤에 이 PR을 넣을 수 있습니다. 버전을 마일스톤으로 관리하면 개발해야 하는 기능을 이슈 트래커에 기재하고, 마일스톤에 해당 이슈를 담아두면 이슈를 닫을 때마다 조금씩 진행률이 오르는 모습을 볼 수 있으며 마감일을 지정하여 지금까지 얼마나 만들었는지, 언제까지 개발해야하는지 관리하기 용이합니다.
- Linked Issues: PR에 언급된 이슈가 자동으로 기록되는 공간입니다. `Closes #(숫자)`, `Fixes #(숫자)` 등의 내용을 작성하여 자동으로 이슈를 닫는 등의 작업을 수행할 수 있습니다.

모든 내용을 다 작성하였으면 `Create pull request` 버튼을 눌러 마무리합니다.