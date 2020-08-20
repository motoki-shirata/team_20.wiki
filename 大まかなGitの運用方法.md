### Githubの位置付け
基本的にTech academyのインフラ[Lesson１６](https://techacademy.jp/my/infra-advanced/infra-advanced/git-team#chapter-3-1)で学んだ方法での開発を行う

***

これから最も使うようになるのは**featureブランチ**

- featureブランチ
    - 機能を実装するためのブランチ。機能の追加や変更、バグ修正などソースコードの修正を行う場所。一つの変更に対して、一つのfeatureブランチをdevelopブランチから作成する。
    - ブランチの名前は変更内容がすぐにわかる名称をつける

- developブランチ
    - 開発の中心になるブランチ
    - 開発中はdevelopブランチを起点として機能毎にブランチ（feature）を作成し、開発完了後にdevelopブランチにマージをして開発した機能を取り込む

- masterブランチ
    - 常に安定したソースコードを置くブランチ。


全体に影響を与える箇所の変更は早めに一人でmasterにマージした方がいいかも。コンフリクト起こさないためにもそのほうがいい気がする。
