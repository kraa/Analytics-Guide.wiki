# Интеграция Firebase Analytics

## Получение файла конфигурации
Для встраивания fireBase в свой проект вам понадобится файл конфигурации для данного проекта. Его можно получить следующим образом: 

1. Создайте проект в консоли [FireBase](https://firebase.google.com/console/)

2. Нажмите на значок шестеренки и выберите Настройки проекта.

3. Откройте карту Ваши приложения и найдите на ней идентификатор пакета приложения, файл конфигурации которого нужно скачать.

4. Нажмите иконку скачивания google-services.json.

Далее скопируйте данный файл в каталог _app/._ вашего приложения

## Добавление SDK
Для подключения sdk к вашему проекту вам необходимо в корневой файл _build.gradle_ добавить библиотеку гугл сервисов 
```xml
buildscript {
    // ...
    dependencies {
        // ...
        classpath 'com.google.gms:google-services:3.0.0'
    }
}
```

Далее в файл проекта _app/build.gradle_ нужно добавить :
```xml
apply plugin: 'com.android.application'

android {
  // ...
}

dependencies {
  // ...
  compile 'com.google.firebase:firebase-core:9.6.1'
  // Getting a "Could not find" error? Make sure you have
  // the latest Google Repository in the Android SDK manager
}

// ADD THIS AT THE BOTTOM
apply plugin: 'com.google.gms.google-services'
```