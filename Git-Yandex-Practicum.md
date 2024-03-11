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
cat file.txt  // (от англ. concatenate and print, «объединить и распечатать») распечатай содержимое текстового файла file.txt.
```

### Удаление

```js
rm about.html          // удали файл  
rmdir images          // удали папку images;
rm -r second-project // удали папку second-project и всё, что она содержит.
```