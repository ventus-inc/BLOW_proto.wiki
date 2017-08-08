0. 更新情報を取得

    `git fetch`

1. developを最新にする

    developブランチで
    `git pull`

2. mergeしたいブランチxxをcommitなしで入れる

    `git merge --no-commit --no-ff xx`

3. 動作確認 & コードレビュー

4. 手元のdevelopを元に巻き戻す

    `git reset --hard`

5. OKだったらgithubのmergeボタンからmerge