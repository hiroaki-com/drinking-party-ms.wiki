### 開発フロー

2022/12/16時点

- main ~ main

```
git branch "ブランチ名"
    or
git checkout -b "ブランチ名"

 :
編集
 :

    git status

git add "変更ファイル名_1" "変更ファイル名_2" "変更ファイル名_3" ...
  
    git status  

git commit -m "コミットコメント" 

    git remote -v

git push origin HEAD (or 現在のカレントブランチ名)

git checkout main

git pull origin main
```