<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-immutable-fs-trees">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-immutable-fs-trees

[![CI](https://github.com/hexlet-components/js-immutable-fs-trees/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-immutable-fs-trees/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-immutable-fs-trees/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-immutable-fs-trees/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-immutable-fs-trees), образовательного проекта.

## Зачем это нужно

Дерево файловой системы из **неизменяемых** узлов: любая правка возвращает новое дерево, старое остаётся прежним.

Нужна курсам, где сравнивают этот подход с изменяемыми деревьями из [@hexlet/trees](https://github.com/hexlet-components/js-trees). На таком сравнении видно, что неизменяемость даёт (безопасное разделение данных) и чего стоит (пересборка пути до корня на каждое изменение).

## Запуск в браузере

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/hexlet-components/js-immutable-fs-trees?quickstart=1)

Кнопка открывает проект в редакторе GitHub Codespaces. Node.js, pnpm и зависимости ставятся сами при создании, это занимает несколько минут. Когда установка закончится, выполните в терминале `make test`.

## Install

```sh
npm install @hexlet/immutable-fs-trees
```

## Usage example

```javascript
import {
  mkfile, mkdir, isDirectory, isFile, map,
} from '@hexlet/immutable-fs-trees';

isFile(mkfile('config')); // true
isDirectory(mkdir('etc')); // true

const tree = mkdir('etc', [mkfile('config'), mkfile('hosts')]);

const callbackFn = (node) => {
  const { name } = node;
  const newName = name.toUpperCase();
  return { ...node, name: newName };
};

map(callbackFn, tree);
// {
//   name: 'ETC',
//   children: [
//     { name: 'CONFIG', meta: {}, type: 'file' },
//     { name: 'HOSTS', meta: {}, type: 'file' }
//   ],
//   meta: {},
//   type: 'directory',
// }
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-immutable-fs-trees/tree/master/docs)
