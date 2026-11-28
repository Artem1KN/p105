# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [ ] атомарные коммиты (по одному от каждого участника)
- [ ] естественный конфликт разрешён: <hash>
- [ ] найдена внутренняя несогласованность: S? сломался после <hash>
- [ ] git bisect: good=<hash>, bad=<hash>, culprit=<hash>
- [ x ] решение: fix / revert / подтяжки — <ссылка>
- [ x ] rebase: <old> → <new>
- [ ] PR + review: <link>
- [ ] cherry-pick / backport: <link>
- [ ] тег v0.4 и release notes
- [ ] TBD-шаг: короткая ветка, сразу в main — <hash>
- [ ] GitFlow-шаг: release-ветка + backport — <link>

## Рефлексия

3–4 предложения: что было самым трудным, где подтяжки, где настоящее исправление.

## Схема истории

Нарисуйте историю (`git log --graph --oneline --all`) в Mermaid:

```mermaid
gitGraph
    commit id: "64c39dc"
    commit id: "7152014"
    commit id: "f93024b"
    commit id: "7d12e1a"
    
    branch feature-branch
    checkout feature-branch
    commit id: "e008ceb"
    commit id: "075defb"
    
    checkout main
    merge feature-branch id: "32d09f4"
    
    checkout scene/artem
    commit id: "68c4c8c"
    commit id: "5a5e6c2"
    commit id: "e84cbd9"
```
