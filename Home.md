Welcome to the ETboard_Arduino_Level2 wiki!

# zip and relase

## zip : 

-. vimtor/action-zip
-. https://github.com/vimtor/action-zip   
-.  버그: 1depth의 folder명은 지정할 수 없음   

## release : 

-. ncipollo/release-action@v1
-. 새로운 job으로 시작하면 zip에서 만들었던 파일이 사라지니, 한 개의 job에서 zip file을 만들고 release 해야 함.
-. RELEASE_TOKEN 만드는 방법은 아래의 youtube를 참고한다.
-. 계정 profile->setting->developer setting->personal access token
-. 리파지토리->setting->secret->actions->new repository secret

## Zip Code Base with Github Actions for Releases

[link](https://www.youtube.com/watch?v=yAkMgcfdok0)

## Download artifacts from a latest GitHub release with bash and PowerShell

[link](https://blog.markvincze.com/download-artifacts-from-a-latest-github-release-in-sh-and-powershell/)

## downloading a file in the latest release

[Is there a link to GitHub for downloading a file in the latest release of a repository?](https://stackoverflow.com/questions/24987542/is-there-a-link-to-github-for-downloading-a-file-in-the-latest-release-of-a-repo)