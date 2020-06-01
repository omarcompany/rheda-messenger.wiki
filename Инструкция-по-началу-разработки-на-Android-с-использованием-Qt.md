Для начала разработки Android приложений с использованием Qt Creator необходимо установить все необходимые модули.

В первую очередь стоит открыть параметры Qt Creator'a:
```
Инструменты -> Параметры -> Устройства -> Вкладка "Android"
```
![Параметры Qt-Creator](https://github.com/omarcompany/rheda-messenger/blob/Wiki-Images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%20%D0%BE%D1%82%202020-05-31%2022-16-48.png)

Далее, если не установлены JDK, SDK, NDK, OpenSSL, а так же не отображаются AVD Manager и SDK Manager необходимо установить Android Studio:
```bash
sudo snap install android-studio
```
Вместе с Android Studio установятся JDK, SDK и SDK Manager 

Далее открываем настройки SDK в Android Studio:
```
File -> Settings -> Appearance & Behavior -> System Settings -> Android SDK
```
Здесь можно выбрать и установить все необходимые компоненты и платформы
![](https://github.com/omarcompany/rheda-messenger/blob/Wiki-Images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%20%D0%BE%D1%82%202020-06-01%2007-03-03.png?raw=true)
![](https://github.com/omarcompany/rheda-messenger/blob/Wiki-Images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%20%D0%BE%D1%82%202020-06-01%2007-03-33.png?raw=true)