## Работа с файлами и папками

### Создание

```js
touch index.html                      //создай файл 
touch index.html style.css script.js // если нужно создать сразу несколько файлов
mkdir second-project                 // создай папку 
```

### Копирование и перемещение

```js
cp file.txt ~/my-dir  // скопируй файл в другое место;
mv file.txt ~/my-dir  // перемести файл или папку в другое место.
```

### Чтение

```js
cat file.txt  // (от англ. concatenate and print) распечатай содержимое файла file.txt.
```

### Удаление

```js
rm about.html          // удали файл  
rmdir images          // удали папку images;
rm -r second-project // удали папку second-project и всё, что она содержит.
```

## Начало работы с Git
 
### Инициализация репозитория
```js 
git init (от англ. initialize, «инициализировать») — инициализируй репозиторий.
```

### Синхронизация локального и удалённого репозиториев

```js
git remote add origin https://github.com/YandexPracticum/first-project.git привяжи локальный репозиторий к удалённому с URL https://github.com/...;
git remote -v             // (от англ. verbose, «подробный») проверь, что репозитории действительно связались;
git push -u origin main  // в первый раз загрузи все коммиты из локального репо в удалённый с названием origin.
git push                // загрузи коммиты в удалённый репо после того, как он был привязан с помощью флага -u.
```