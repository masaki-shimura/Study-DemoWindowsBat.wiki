### 概要
GitHubActionの勉強に関するメモを一部記述します。

### YAMLファイルの保存場所について
* YAMLファイルはメインブランチにあることでGitHubに反映される。
* GitHubActionを使用する際の最低限のフォルダ構成は下記のような形

```
|-- hello-world (repository)
|   |__ .git
|   |__ .github                           #←追加する
|       └── workflows                     #←追加する
|           └── my-first-workflow.yml     #←追加する
```
