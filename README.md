# Git Meta — сохранение владельца, группы и прав в Git

## Описание

Этот набор скриптов позволяет автоматически сохранять владельца, группу и права доступа файлов (включая suid и sgid) при коммите и восстанавливать их при checkout и merge.

## репозиторий должен быть проинициализирован
```bash
git init -b main
```

## Установка

1. Скопируйте папку `git-meta` в корень репозитория.

2. Скопируйте скрипты хуков в `.git/hooks/` и сделайте их исполняемыми:

```bash
cp .git-meta/githooks/pre-commit .git/hooks/pre-commit
cp .git-meta/githooks/post-checkout .git/hooks/post-checkout
cp .git-meta/githooks/post-merge .git/hooks/post-merge
chmod +x .git/hooks/pre-commit .git/hooks/post-checkout .git/hooks/post-merge
chmod +x .git-meta/git-meta-restore .git-meta/git-meta-save
```

<!-- 3. Убедитесь, что в системе установлены утилиты `jq` и есть права на смену владельцев (для восстановления):

```bash
sudo apt install jq -y
``` -->

## Использование

```bash
git add . -v
git commit -m "test"
```

- При `git commit` хуки автоматически сохранят владельца, группу и права изменённых файлов в `.git-meta/metadata`.

- При `git checkout` и `git merge` хуки восстановят эти атрибуты.

## Примечания

- Для смены владельцев нужны права root или соответствующие capabilities.

- Если имя пользователя или группы отсутствует на целевой системе, используется числовой UID/GID.

- Папка `.git-meta` коммитится в репозиторий.

## После git clone
```bash 
cp -r .git-meta/githooks/* .git/hooks/
chmod +x .git/hooks/*
chmod +x .git-meta/git-meta-save .git-meta/git-meta-restore
.git-meta/git-meta-restore
```

