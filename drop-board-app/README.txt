[핫템언제? APK 만들기 - 컴퓨터에서 약 10분]

1. github.com 에서 무료 계정을 만들고 로그인합니다.
2. 오른쪽 위 + 버튼 > New repository 를 눌러 저장소를 하나 만듭니다.
   (이름: drop-board, Public 선택, Create repository)
3. 만든 저장소 화면에서 "uploading an existing file" 링크를 누르고,
   이 폴더 안의 파일 전부(.github 폴더 포함)를 끌어다 놓은 뒤 Commit changes 를 누릅니다.
   - .github 폴더가 올라가지 않으면: Add file > Create new file 을 누르고
     이름칸에  .github/workflows/build-apk.yml  을 입력한 뒤,
     이 폴더의 build-apk.yml 내용을 붙여넣고 Commit 합니다.
4. 위쪽 Actions 탭 > Build APK 가 자동으로 실행됩니다. 초록 체크가 뜰 때까지 약 5분 기다립니다.
   (실행이 안 되면 Build APK 를 눌러 Run workflow 를 누르세요.)
5. 완료된 실행을 눌러 맨 아래 Artifacts 의 drop-board-apk 를 내려받아 압축을 풉니다.
6. app-debug.apk 를 폰으로 옮겨 설치합니다.
   (설치할 때 "출처를 알 수 없는 앱 허용"을 한 번 켜야 합니다.)

※ 인터넷이 연결되어 있어야 글꼴이 정상 표시됩니다.
※ 일정 데이터는 앱 안에 들어 있어서, 새 일정은 Claude에게 업데이트를 요청한 뒤 위 과정을 다시 하면 반영됩니다.

※ assets 폴더에 앱 아이콘이 들어 있습니다(오렌지 배경의 물음표 달력). 같은 이름의 PNG로 바꿔 올리면 아이콘이 바뀝니다.
