- heo 에서 작업하고 올리기

    git add.

    git commit -m “어쩌구”

    git push origin heo
***


- 마스터에서 heo내용 합치기

    git checkout master

    git merge heo

***

- heo가 master브랜치 끌어오기

    git checkout master
    
    git pull origin master

    git checkout heo

    git merge master 

***

- git pull 하던 중 충돌(강제로 pull) 

    https://frontdev.tistory.com/entry/GIT-Conflict%EC%B6%A9%EB%8F%8C-%EB%82%AC%EC%9D%84-%EB%95%8C-%EA%B0%95%EC%A0%9C%EB%A1%9C-Pull-%ED%95%98%EA%B8%B0

    git fetch --all

    git reset --hard origin/master

    git pull origin master

***

- 마스터 브랜치에서 kim 브랜치 merge 중 충돌

    MERGING뜸

    =>

    충돌난 부분 해결하고

    =>

    git add .

    git commit -m "어쩌구"

    git merge kim
