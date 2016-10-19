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

## Инициализация аналитики

Для дальнейшего удобства опишем класс настройки объекта аналитики и его получения

```java
public class FirebaseAnalyticsInstance {
    private final FirebaseAnalytics mAnalytics;

    public FirebaseAnalyticsInstance(MyApplication application) {
        mAnalytics = FirebaseAnalytics.getInstance(application.getApplicationContext());
        configurFirebaseAnalytics(application);
    }

    public FirebaseAnalytics getAnalyticsInstance() {
        return mAnalytics;
    }

    private void configurFirebaseAnalytics(MyApplication application) {
        // userId - идентификатор пользователя , для более удобного и информативного треккинга
        String userId = Integer.toString(application.getUserID());
        mAnalytics.setUserId(userId);
    }
}
```

Его инициализацию необходимо произвести в вашем классе Application, в методе _onCreate()_

```java
@Override
public void onCreate() {
    super.onCreate();
    mFirebaseAnalyticsInstance = new FirebaseAnalyticsInstance(this);
}
```

Также в Application необходимо описать метод получения объекта аналитики:

```java
public FirebaseAnalytics getmFirebaseAnalytics() {
    return mFirebaseAnalyticsInstance.getAnalyticsInstance();
}
```

## Обработка собственных событий

Для удобства обработки собственных событий введем новый класс описывающий событие:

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
        FirebaseAnalytics analytics = application.getmFirebaseAnalytics();
        analytics.logEvent( mEventName, params );
    }
}
```

## Данные о пользователе

По умолчанию с каждого пользователя собирается следующий набор данных:

| Наименование | Тип | Описание |
| --- | --- | --- |
| Age |	Text | Identifies users by six categories: 18-24, 25-34, 35-44, 45-54, 55-64, and 65+ |
| App Store | Text | The store from which the app was downloaded and installed. |
| App Version | Text | The versionName (Android) or the Bundle version (iOS) |
| Country | Text | The country the user resides in. |
| Device Brand | Text | The brand name of the mobile device (e.g. Motorola, LG or Samsung) |
| Device Category | Text | The category of the mobile device (e.g. mobile or tablet) |
| Device Model | Text | The mobile device model name (e.g. iPhone 5s or SM-J500M) |
| First Open Time | Number | The time (in microseconds, UTC) at which the user first opened the app |
| Gender | Text | Identifies users as either male or female. |
| Interests | Text | Lists the interests of the user, e.g. "Arts & Entertainment, Games, Sports" |
| Language | Text | The language setting of the device OS (e.g. en-us or pt-br) |
| New/Established | N/A | New: First opened the app within the last 7 days. Established: First opened the app more than 7  days ago. |
| OS Version | Text | The version of the device OS (e.g. 9.3.2 or 5.1.1) |

Также можно добавлять и собственные данные о пользователе. Для этого необходимо: 
* Зарегистрировать данное свойство в консоли FireBase
* Добавить передачу данного свойства. Для этого необходимо в классе _FirebaseAnalyticsInstance_ в методе _configurFirebaseAnalytics_ добавить запись свойства:

```java
mFirebaseAnalytics.setUserProperty(НАИМЕНОВАНИЕ_СВОЙСТВА, ЗНАЧЕНИЕ_СВОЙСТВА);
```