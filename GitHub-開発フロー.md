# GitHub x IntelliJ IDEA

<a href="http://kik.xii.jp/archives/179">
![http://kik.xii.jp/wp/wp-content/uploads/2012/07/github2.png](http://kik.xii.jp/wp/wp-content/uploads/2012/07/github2.png)
</a>

## 初期設定

### folk (upstream/master -> origin/master)
* GitHub folk ボタンを押す

### Clone (origin/master -> local/master)
* IntelliJ IDEA > VCS > Checkout from Version Control > `GitHub`

## 開発サイクル

### Branch (local/master -> local/branch)
* IntelliJ IDEA > VCS > Git > `Branches` > `New Branch`

### ソースコード編集 (local/branch)

### Commit (local/branch)
* IntelliJ IDEA > VCS > Git > `Commit File`

### Push (local/branch -> origin/branch)
* IntelliJ IDEA > VCS > Git > `Push`

<a href="http://kik.xii.jp/archives/179">
![http://kik.xii.jp/wp/wp-content/uploads/2012/07/github1.png](http://kik.xii.jp/wp/wp-content/uploads/2012/07/github1.png)
</a>

### Checkout Master (local/branch -> local/master)
* IntelliJ IDEA > VCS > Git > `Branches` > `master -> origin/master`

### Pull (upstream/master -> local/master)
* IntelliJ IDEA > VCS > Git > `Pull`
  * Remote: `upstream`
  * Branches to merge: `upstream/master`

### Push (local/master -> origin/master)
* IntelliJ IDEA > VCS > Git > `Push`

### Checkout Branch (local/master -> local/branch)
* IntelliJ IDEA > VCS > Git > `Branches` > `branch`

### Rebase Branch (local/master -> local/branch)
* IntelliJ IDEA > VCS > Git > `Rebase`
  * Branch: `local/branch`
  * Onto: `refs/heads/master`

### Push (local/branch -> origin/branch)
* IntelliJ IDEA > VCS > Git > `Push`

### Pull Request (origin/branch -> upstream/branch)
* IntelliJ IDEA > VCS > Git > `Create Pull Request`

### Merge (upstream/branch -> upstream/master)
* GitHub Pull Request で Merge ボタンを押す
