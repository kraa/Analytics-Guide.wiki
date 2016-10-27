# Интеграция AppsFlyer

## Добавление AppsFlyer Android SDK в проект

* В  _/your_project/build.gradle_ добавляем главный репозиторий Maven
```xml
repositories {
    jCenter() 
}
```
* В  _your_project/app/build.gradle_ добавляем зависимость с последней версией библиотеки AppsFlyer (на данный момент 4.6.0)
```xml
dependencies {
    compile 'com.appsflyer:af-android-sdk:4.6.0'
}
```
* В _AndroidManifest.xml_ добавляем необходимые разрешения
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
Опционально:
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
```
* [Добавить Google Play Services в проект](https://developers.google.com/android/guides/setup)

## Отслеживание компаний

Для отслеживания компаний нам необходимо описать приемник широковещательных сообщений. Для этого можно использовать как предоставляемый библиотекой класс, так и описать свой собственный. Если нет необходимости в каких-либо специфических действиях, то лучше использовать первый вариант.
* Добавить объявление BroadcastReceiver в _AndroidManifest.xml_
```xml
<receiver android:name="com.appsflyer.MultipleInstallBroadcastReceiver" android:exported="true">
  <intent-filter>
     <action android:name="com.android.vending.INSTALL_REFERRER" />
  </intent-filter>
</receiver>

<!—Остальные ваши  Broadcast Receiver должны идти следом -->    
<receiver android:name="MyReceiver" android:exported="true">
	<intent-filter>
    	<action android:name="com.android.vending.INSTALL_REFERRER" />
	</intent-filter>
</receiver>
```
* Также есть возможность описать свой кастомный BroadcastReceiver
```xml
<receiver
    android:name=".receiver.InstallTracker"
    android:permission="android.permission.INSTALL_PACKAGES"
    android:enabled="true"
    android:exported="true" >
    <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />
    </intent-filter>
</receiver>
```
```java
public class InstallTracker extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        final String action = intent.getAction();
        if (action.equals("com.android.vending.INSTALL_REFERRER")) {
              // Обработать событие инстала
         }
    }
}
```
## Инициализация SDK (треккинг события Install)
На странице AppsFlyer Dashboard получаем DEV KEY

![](https://support.appsflyer.com/hc/en-us/article_attachments/203035746/DevKey.png)

Для дальнейшего удобства пропишем данный ключ в строковую константу в ресурсы _strings.xml_:
```xml
<string name="appsflyer_key">xxxxxxxxxxxxxxxxxx</string>
```
Для удобства инициализации AppsFlyer можно добавить ее в отдельный класс. Например, такой:
```java
public final class AppsFlyer {
   public void execute(MyApplication application) {
       String devKey = application.getResources().getString(R.string.appsflyer_key);
       AppsFlyerLib.getInstance().startTracking(application, devKey);
       configureAppsFlyer(application);
   }

   /**
    * Основная конфигураци AppsFlyer
    */

   private void configureAppsFlyer(MyApplication application) {
       // userId - идентификатор пользователя , для более удобного и информативного треккинга
       String userId = Integer.toString(application.getUserID());
       // Уникальный номер устройства
       String androidId = Settings.Secure.getString(application.getContentResolver(),
               Settings.Secure.ANDROID_ID);
       // В случае дебага не отправляем события для того, чтобы не портить статистику
       if (application.isDebug()) {
           AppsFlyerLib.getInstance().setDebugLog(true);
       }
       AppsFlyerLib.getInstance().setCustomerUserId(userId);
       AppsFlyerLib.getInstance().setAndroidIdData(androidId);
       //setDeepLink(Activity);
   }

   /**
    * Для deepLink на активити необходимо вызвать этот метод в onCreate необходимого активити
    */
   public void setDeepLink(Activity activity) {
       AppsFlyerLib.getInstance().sendDeepLinkData(activity);
        AppsFlyerLib.getInstance().registerConversionListener(activity, new AppsFlyerConversionListener() {
            @Override
            public void onInstallConversionDataLoaded(Map<String, String> map) {
                
            }

            @Override
            public void onInstallConversionFailure(String s) {

            }

            @Override
            public void onAppOpenAttribution(Map<String, String> map) {
                // доступ к атрицуции. Нужен для OneLink
            }

            @Override
            public void onAttributionFailure(String s) {

            }
        });
   }

   /**
    * Для отслеживания перехода по пуш нотификации на активити необходимо
    * вызвать данный метод в onCreate активити, которая открывается
    * по клику на нотификацию
    */
   public void measurementNotification(Activity activity) {
       AppsFlyerLib.getInstance().sendPushNotificationData(activity);
   }
}
```
Теперь для инициализации библиотеки нам достаточно в onCreate у Application просто вызвать следующий код:
```java
new AppsFlyer().execute(this);
```

Теперь библиотека будет отслеживать **события инстала и обновления**.

## Треккинг собственных событий

Для удобства треккинга напишем вспомогательный класс, описывающий событие:
```java
public class AppsFlyerEvent {
   final String mEventName;
   final Map<String, Object> mEventValues;
   final Set<Integer> mBrands;

   public AppsFlyerEvent(Builder builder) {
       mEventName = builder.mEventName;
       mEventValues = builder.mEventValues;
       mBrands = builder.mBrands;
   }

   public static class Builder {
       final String mEventName;
       final Map<String, Object> mEventValues;
       final Set<Integer> mBrands;

       public Builder(String eventName) {
           mEventName = eventName;
           mEventValues = new HashMap<>();
           mBrands = new HashSet<>();
       }

       public Builder addBrand(int brandId) {
           mBrands.add(brandId);
           return this;
       }

       public Builder addParameter(String parameterName, Object value) {
           mEventValues.put(parameterName, value);
           return this;
       }

       public AppsFlyerEvent create() {
           return new AppsFlyerEvent(this);
       }
   }

   public void commit(Context applicationContext) {
       AppsFlyerLib.getInstance().trackEvent(applicationContext, mEventName, mEventValues);
   }
}
```
В дальнейшем для треккинга какого-либо частного события достаточно будет вызвать следующий код:
```java
new AppsFlyerEvent.Builder(ТИП_СОБЫТИЯ)
       .addBrand(КОД_БРЭНДА)
       .addParameter(КОД_ПАРАМЕТРА, ЗНАЧЕНИЕ_ПАРАМЕТРА)
       .create()
       .commit(getApplication());
```
Пример использования:
```java
new AppsFlyerEvent.Builder(AFInAppEventType.PURCHASE)
       .addBrand(brandId)
       .addParameter(AFInAppEventParameterName.PRICE,  "10")
       .addParameter(AFInAppEventParameterName.CURRENCY,  "RUB")
       .addParameter(AFInAppEventParameterName.CONTENT_TYPE, "coin")
       .create()
       .commit(getApplication());
```
Класс _AFInAppEventType_ описывает основные рекомендуемые типы событий треккинга. Класс _AFInAppEventParameterName_ описывает основные рекомендуемые параметры треккинга. Можно использовать свои собственные.

AppsFlyer's In-App Events Report предоставляют in-app действия только из non-organic установок.

Для каждого in-app действия доступна следующая информация по-умолчанию:

| Column Name | Описание |
| --- | --- |
| Click Time | Click time - Example 2014-01-01 21:42:01 |
| Install Time | Install time - Example 2014-01-01 21:42:01 |
| Event Time | In-app event time - Example 2014-01-01 21:42:01 |
| Event Name | In-App event name | 
| Event Value | Event numeric value | 
| Currency | Customer currency |  
| Agency/PMD (af_prt) | Agency / Partner Name |  
| Media Source (pid) | Media source that generates the install (pid=media source) |   
| Campaign (c) | Campaign name (c= campaign name) |    
| Site Id(af_siteid) | Publisher ID(af_saf_siteidteid) |  
| Cost Per Install(af_cpi) | Cost Per Install (CPI) |
| Country Code | Country code by IP address |
| City | City Name by IP address |
| IP | Device IP address | 
| WIFI | WIFI connection - Yes / NO | 
| Language | Device language | 
| AppsFlyer Device Id | Unique proprietary Id generated by AppsFlyer for every install | 
| Customer User Id | Developer Customer User Id | 
| Android Id | Device Android Id | 
| IMEI | Device IMEI | 
| MAC | Device MAC address | 
| Advertising Id | Android Advertising Id | 
| Device Type | Device manufacturer and model | 
| OS Version | Android OS version | 
| SDK Version | AppsFlyer SDK Version | 
| App Version | App Version | 
| Operator | Operator | 
| Carrier | Carrier | 
| Sub Param 1-6(af_sub1-6) | Additional parameter that can be placed on the link | 

## Предустановленные типы событий и их параметры
Существует список событий (перечислены в классе _AFInAppEventType_) и соответствующих им параметров (перечислены в классе _AFInAppEventParameterName_). Вот некоторые из них, которые могут быть полезны:

| Наименование | Описание | Параметры |
| --- | --- | --- |
| AFInAppEventParameterName.ADDED_PAYMENT_INFO | Используется для треккинга конфигурации платежа | AFInAppEventParameterName.SUCCESS |
| AFInAppEventParameterName.ADD_TO_CART | При добавлении в корзину | AFInAppEventParameterName.PRICE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.CURRENCY, AFInAppEventParameterName.QUANTITY |
| AFInAppEventParameterName.ADD_TO_WISHLIST | При добавлении в wishlist | AFInAppEventParameterName.PRICE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.CURRENCY, AFInAppEventParameterName.QUANTITY |
| AFInAppEventParameterName.SIGN_UP | Используется для треккинга способа регистрации | AFInAppEventParameterName.REGSITRATION_METHOD |
| AFInAppEventParameterName.PURCHASE | При треккинге оплаты | AFInAppEventParameterName.REVENUE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.CURRENCY, AFInAppEventParameterName.QUANTITY, AFInAppEventParameterName.VALIDATED, AFInAppEventParameterName.RECEIPT_ID, AFInAppEventParameterName.ORDER_ID |
| AFInAppEventParameterName.RATED | При треккинге голосования за приложение/что-либо | AFInAppEventParameterName.RATING_VALUE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.MAX_RATING_VALUE |
| AFInAppEventParameterName.SEARCH | При треккинге поиска | AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.SEARCH_STRING, AFInAppEventParameterName.DATE_A, AFInAppEventParameterName.DATE_B, AFInAppEventParameterName.DESCRIPTION_A, AFInAppEventParameterName.DESCRIPTION_B, AFInAppEventParameterName.SUCCESS |
| AFInAppEventParameterName.CONTENT_VIEW | При треккинге просмотра товара | AFInAppEventParameterName.PRICE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.CURRENCY |
| AFInAppEventParameterName.CONTENT_VIEW | При треккинге просмотра товара | AFInAppEventParameterName.PRICE, AFInAppEventParameterName.CONTENT_TYPE, AFInAppEventParameterName.CONTENT_ID, AFInAppEventParameterName.CURRENCY |
| AFInAppEventParameterName.SHARE | При треккинге share | AFInAppEventParameterName.DESCRIPTION |
| AFInAppEventParameterName.INVITE | При треккинге приглашения | AFInAppEventParameterName.DESCRIPTION |
| AFInAppEventParameterName.LOGIN| При треккинге login | нет |

## Треккинг события Uninstall

Для отслеживания Uninstall необходимо:
* В _AndroidManifest.xml_ добавить следующие разрешения
```xml
<uses-permission android:name="android.permission.WAKE_LOCK" />
    <permission android:name="YOUR-PACKAGE-NAME.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />
    <uses-permission android:name="<your-package-name>.permission.C2D_MESSAGE" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
```
* В _AndroidManifest.xml_ добавить описание сервисов
```xml
<receiver
     android:name="com.google.android.gms.gcm.GcmReceiver"
     android:exported="true">
     <intent-filter>
           <action android:name="com.google.android.c2dm.intent.RECEIVE" />
     </intent-filter>
</receiver>
<service android:name="com.appsflyer.InstanceIDListener" android:exported="false">
     <intent-filter>
           <action android:name="com.google.android.gms.iid.InstanceID"/>
     </intent-filter>
</service>
```
* Расширить класс AppsFlyer добавив строку до вызова startTracking
`AppsFlyerLib.getInstance().setGCMProjectNumber(application, <gcm_project_number>);`
Для получения _gcm_project_number _проект должен быть зарегистрирован в [FireBase](https://console.firebase.google.com)(предпочтительнее) или [Google Developers](https://console.developers.google.com/project)

![](https://support.appsflyer.com/hc/en-us/article_attachments/207033103/firebase.png)

## Треккинг инсталов не с Google Play

Для этого в _AndroidManifest.xml_ необходимо описать информацию о канале получения. Например:
```xml
<meta-data android:name="CHANNEL" android:value="Amazon" />
Или
<meta-data android:name="CHANNEL" android:value="Standalone"/>
```
Значение [CHANNEL должно быть зарегистрировано](https://support.appsflyer.com/hc/en-us/articles/207447023-Tracking-Installs-for-Out-Of-Store-Applications) в консоли AppsFlyer.

## DeepLink

Для deepLink на активити необходимо вызвать данный метод в onCreate необходимого активити:

```java
new AppsFlyer().setDeepLink(this);
```

Также следует помнить, что все активити, которые должны быть открыты по deeplink должны иметь следующие фильтры интентов в AndroidManifest.xml
```xml
<intent-filter>
               <action   android:name="android.intent.action.VIEW" />
               <category android:name="android.intent.category.DEFAULT" />
               <category android:name="android.intent.category.BROWSABLE" />
               <data     android:scheme="your unique scheme" />
</intent-filter>
```

## Deeplink с использованием OneLink

Для работы необходимо встроить DeepLink из предыдущего пункта.
Далее, например, у нас была OneLink ссылка:

`http://<app_name>.onelink.me/1640755593?af_dp=agoda%3A%2F%2Fhome&is_retargeting=true&af_sub1=bangkok`

По DeepLink откроется приложение на активити, в котором описан deeplink.В параметре af_dp передается ссылка дипплинка. По ней и отработает открытие.
Также в метод _onAppOpenAttribution_ (класс _AppsFlyer_) в слушателе _AppsFlyerConversionListener_ приходят остальные распарсенные данные из onelink ссылки. 

## Треккинг преходов на экраны по нотификации.

Для отслеживания перехода по пуш нотификации на активити необходимо вызвать данный метод в onCreate активити, которая открывается по клику на нотификацию:

```java
new AppsFlyer().measurementNotification(this);
```

## Тестирование работоспособности встроенного AppsFlyer

Для этого необходимо:
* Встроить в свое приложение  AppsFlyer. Приложение может быть как опубликованным в Google Play, так и нет.
* [Скачать тестовое приложение от AppsFlyer](https://play.google.com/store/apps/details?id=com.appsflyer.referrerSender)
* Запустив приложение вы увидите подобный интерфейс:

<img src="https://support.appsflyer.com/hc/en-us/article_attachments/206374523/1.png" height="400" width="270" />

Нажав на зеленый знак вопроса, высветится окно с данными для “Белого листа”. Отправьте эти данные себе на почту.

![](https://support.appsflyer.com/hc/en-us/article_attachments/203891763/Test_2.png)

Эти данные должны быть зарегистрированы в [WhiteList ](https://support.appsflyer.com/hc/en-us/articles/207031996--Whitelisting-a-Test-Device) как тестовое устройство.
* Введите PackageName или наименование приложения в строке поиска “Select an app...”
* Нажать Start testing.
Если не произошло никакой ошибки, то будет выведен следующий результат:

![](https://support.appsflyer.com/hc/en-us/article_attachments/203678176/Test_3.png)

В консоли AppsFlyer Dashboard переходим в раздел Integrated Partners Configuration.  Ищем партнера AppsFlyer_Test и видим трек одного инстала:

![](https://support.appsflyer.com/hc/en-us/article_attachments/203891773/Test_4.png)

Если же программа выдаст ошибку, то по ее коду можно понять в чем проблема:

| Код ошибки | Текст | Описание |
| --- | --- | --- |
| 1 | Please make sure you have added your app to the AppsFlyer's dashboard | Add your package name in your AppsFlyer dashboard. |
|2 | Your_PackageName is not installed | Install your integrated app and run the test again. |
| 3 | android.permission.INTERNET is missing from the AndroidManifest.xml | Add the Internet permission to your app’s manifest, without it the SDK will not run. |
| 4 | This app cannot be monitored. Please make sure you are using AppsFlyer SDK version 4.4.0 or higher, and that the BroadcastReceiver is correctly configured | Upgrade your SDK’s JAR file (or build.gradle) to the latest, and make sure to properly include AppFlyer’s BroadcastReceiver (Which must be the first ‘INSTALL_REFERRER’ receiver in your application tag). |
| 5 | AppsFlyer’s BroadcastReceiver is missing from the AndroidManifest.xml | Your referrer could not be collected from the app (this message applies for unpublished apps as well). Make sure you integrated your BroadcastReceiverproperly. |
| 6 | Google Services is not integrated correctly | Could not collect your Advertising ID from the app. Make sure to properly integrate Google Play Services in your app, as this can cause a problem with attribution. |
| 7 | Dev Key could not be verified. Please check your dashboard for your account’s Dev Key | Make sure you entered the proper Dev Key, which can be found in your dashboard under “SDK Integration” tab. |
| 8 | This app can not be monitored. Please make sure that you have and active internet connection, and that sendDeepLinkData() is presend in your deeplinked activity | Your app is being opened via your browser - a bad internet connection may lead to the Test App being timeout. If you do not use sendDeepLinkData() in your activity, the deeplink launch will not be attributed. |
| 9 | You are trying to test a Plugin. The Integration Test App currently supports only Native Android apps. | The Test App does not support Unity plugin. |