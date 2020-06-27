# 설치
다음 명령을 실행하면 파이썬라이브러리와 settings.json 파일과 program_list.json 파일이 생성됩니다. 이를 수정해서 사용하세요. 

`$ ./install.sh`

torrent_web_scraper를 실행하면, settings.json 파일과 program_list.json 파일에서 설정 내용을 가져옵니다. settings.json 파일에는 로컬 컴퓨터의 transmission 정보가 담겨있고 program_list.json 파일에는 다운로드를 진행할 TV 프로그램 정보가 담겨있습니다. torrent_web_scraper는 다운로드할 TV 프로그램 정보가 새로 업로드 되었는지 토렌트 사이트를 검색합니다.