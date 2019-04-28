# Git Wiki
## 7기 세미나에서 다뤘던 Git

0주차 개발환경 세팅: git 설치
1주차 웹의 기초: git의 필요성
git 저장소 만들기
[pangpangmandu/snulion7th](https://github.com/pangpangmandu/snulion7th) 를 **fork**
레포를 fork한다는 것은 무엇을 의미하나요?* [Fork a repo - GitHub Help](https://help.github.com/en/articles/fork-a-repo)
fork한 repository를 **clone**
레포를 cloning한다는 것은 무엇을 의미하나요?*[Cloning a repository - GitHub Help](https://help.github.com/en/articles/cloning-a-repository)
*The difference between git clone and git fork*
[github - Are Git forks actually Git clones? - Stack Overflow](https://stackoverflow.com/questions/6286571/are-git-forks-actually-git-clones)
*기존 로컬 디렉토리(노트북에 저장되어 있는 프로젝트)를 github에 업로드하기*
[Adding an existing project to GitHub using the command line - GitHub Help](https://help.github.com/en/articles/adding-an-existing-project-to-github-using-the-command-line)

우리는 (SNS 웹 사이트를 완성하는 것을 목표로) 세미나/과제 등을 기준으로 버전 관리를 하고 있다
		* commit 시에 유의할 점: 단일 작업 단위 별로 커밋한다!
```bash
$ git add .
$ git commit -m "3-CRUD-homework"
$ git push		
```
```bash
$ git add .
```
```bash
$ git commit -m "Git-seminar"
```
```bash
$ git push
```

## Git의 기초
[Git은 뭐고 Github은 뭔가요? - YouTube](https://www.youtube.com/watch?v=Bd35Ze7-dIw)
Git은 ::스냅샷의 스트림::이다(vs 차이를 기반으로 하는 버전 관리)
Git은 커밋하거나 프로젝트의 상태를 저장할 때마다 파일이 존재하는 그 순간을 중요하게 여긴다. 파일이 달라지지 않았으면 Git은 성능을 위해서 파일을 새로 저장하지 않는다. 단지 ::이전 상태의 파일에 대한 링크::만 저장한다. Git은 데이터를*스냅샷의 스트림*처럼 취급한다. ref. Git Doc [Git - Git 기초](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EA%B8%B0%EC%B4%88)[image:AAE4F892-EAA1-4A06-8DBB-29A208CA849F-99614-000111A5808295B3/snapshots.png]
차이만을 저장하는 버전관리 방식보다 스냅샷을 저장하는 깃이 더 빠른 이유*  [image:AB9F1C5D-267B-409A-B6B4-45127A64F151-99614-0001118F184725FB/snapshot-delta.png]
Git에서 커밋을 하면 워크스페이스 전체가 스냅샷으로 저장되지만 덩치가 배로 불어나지는 않는다. Git은 마지막 커밋의 스냅샷만 통째로 저장하고 나머지 커밋에 대해서는 스냅샷과 스냅샷이 차이를 기록한 ‘델타’를 저장하기 때문이다. 이렇게 하면 버전별로 전체 스냅샷을 모두 저장하지 않아도 마지막 스냅샷을 기준으로 특정 시점의 스냅샷을 만들 수 있다. 저장소의 크기도 자연히 줄어든다. (Git을 개발한 측에서는 VCS 중에서 저장소 크기가 가장 작다고 주장한다)
			ref. [버전 관리 시스템 Git 기초 | blog.rhostem.com](https://blog.rhostem.com/posts/2017-01-07-git-basic)
	 Git은 거의 모든 명령을 로컬에서 실행한다
		프로젝트의 모든 히스토리가 로컬에 존재하기 때문에 매우 빠른 속도를 자랑한다
		또한, 오프라인 상태에서도 버전 관리가 가능하다
		*local vs remote?*
	::Git의 세 가지 상태::
		Modified: 수정한 파일을 아직 로컬 데이터베이스에 커밋하지 않은 것을 말한다.
                Staged: 현재 수정한 파일을 곧 커밋할 것이라고 표시한 상태를 의미한다.
		Committed: 데이터가 로컬 데이터베이스에 안전하게 저장됐다는 것을 의미한다.
		`$ git add .` `$ git commit -m` `$ git push`와 연결시켜 설명[image:C34198C9-7140-4A57-9EAE-FCC82EA72BE5-99614-0001129FCC99FD51/211D7846570CDE0604.png]

## [실습?] Git Branch와 merge
::[Git - 브랜치와 Merge 의 기초](https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EB%B8%8C%EB%9E%9C%EC%B9%98%EC%99%80-Merge-%EC%9D%98-%EA%B8%B0%EC%B4%88)::
	- 새 브랜치 생성하기 `$ git branch jinsun` 
	- 브랜치 이동하기 `$ git checkout jinsun`
		- HEAD: ‘지금 작업하는’ 로컬 브랜치를 ‘가리킴’
		- 새 브랜치 생성 + 브랜치 이동 `$ git checkout -b jinsun`
		- 브랜치 목록 보기 `$ git branch`
	* 새로 만든 브랜치를 master 브랜치에 합치기(merge)  [image:F049DB55-BA98-41D8-ACF3-12449D7ECF8C-99614-000113D18D949174/basic-merging-1.png] [image:757DFC67-8858-49D4-A118-43349A0DA6FA-99614-000113D738D9E24D/basic-merging-2.png]
```
$ git checkout master
$ git merge jinsun 
```

	* 충돌 발생 auto merging conflict
```
$ git merge iss53
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```
```
$ git status
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)

    both modified:      index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

	* 충돌 해결: 수동으로 해결
```
<<<<<<< HEAD:index.html
<div id="footer">contact : email.support@github.com</div>
=======
<div id="footer">
 please contact us at support@github.com
</div>
>>>>>>> iss53:index.html
```
	* `$ git add .` 
	* `$ git status`로 staging area에 저장되었는지 확인
	* `$ git commit`
	* 브랜치 삭제하기 `$ git branch -d hotfix`
	* *branch 관리*:
		* long-running branch:배포했거나 배포할 코드만 master 브랜치에 merge해서 안정 버전의 코드만 master 브랜치에 두기