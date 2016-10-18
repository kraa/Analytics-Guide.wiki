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

```java
public class FirebaseEvent {
    final String mEventName;
    final Map<String, String> mEventValues;

    public FirebaseEvent(Builder builder) {
        mEventName = builder.mEventName;
        mEventValues = builder.mEventValues;
    }

    public static class Builder {
        final String mEventName;
        final Map<String, String> mEventValues;

        Builder (String eventName) {
            mEventName = eventName;
            mEventValues = new HashMap<>();
        }

        public FirebaseEvent.Builder addParameter(String parameterName, String value) {
            mEventValues.put(parameterName, value);
            return this;
        }

        public FirebaseEvent create() {
            return new FirebaseEvent(this);
        }
    }

    public void commit(MyApplication application) {
        Bundle params = new Bundle();
        for (Map.Entry<String, String> entry : mEventValues.entrySet()) {
            String key = entry.getKey();
            String value = entry.getValue();
            params.putString(key, value);
        }
        FirebaseAnalytics analytics = FirebaseAnalytics.getInstance(application.getApplicationContext());

        // userId - идентификатор пользователя , для более удобного и информативного треккинга
        String userId = Integer.toString(application.getUserID());
        analytics.setUserId(userId);

        analytics.logEvent( mEventName, params );
    }
}
```