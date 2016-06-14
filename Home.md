# 開発の手順

## 1. 新しく機能を付け足すとき

```
git checkout master
git pull
git branch -m branch-name
```

## 2. ローカルのソースを変更したとき

```
git add [modified files]
git commit -m "commit message"
```

## 3. 機能の開発が終わったとき

```
git push origin [branch-name]
```

GitHubのページでPRを作る。
