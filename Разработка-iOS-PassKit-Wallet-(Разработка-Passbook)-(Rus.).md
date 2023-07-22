# Разработка iOS PassKit Wallet (Разработка Passbook)

## Введение
Wallet НазываетсяPassbookДля пользователей это комплексный центр управления счетами и ваучерами. Вы можете добавить все свои посадочные талоны, билеты в кино, купоны и другие ваучеры вWallet, Вы можете просмотреть баланс, дату истечения срока, местонахождение и другую информацию о ваучере в нем и использовать его напрямуюWallet Вы можете видеть все свои счета и ваучеры.

Для разработчиков поддержкаWallet , Может предоставить пользователям более унифицированный и удобный способ управления учетными данными, который удобен для пользователей.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/8e852590-e075-4827-9a3e-3d1d0aa615a5)

Wallet в состоянии пройти“Passes” Чтобы добавить, ApplePasses Может включать изображения (логотип, эскиз), штрих-код, QR-код, текст, дату и т. Д.APNs Отправьте информацию об обновлении.

pass Библиотека содержит пользовательскиеpasses Информация, которую пользователи могут передатьWallet Просмотр и управлениеpasses。


## Классификация
Ваучеры на билеты, которые можно добавить в кошелек, делятся на следующие 5 категорий.

- Boarding pass
посадочный талон, например билет на самолет или поезд.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/d2f4189a-7e58-415d-adb9-b94ee2583a31)

- Coupon
Купоны, например купоны на скидку, купоны на скидку. Обычно это одноразовый купон.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/8f728de4-b646-46e8-8cfe-96cef7ed4f9d)

- Event ticket
билеты, например билеты в кино, билеты на выступления.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/63b89ec0-abf5-4f83-b727-1a06e5cc4552)

- Generic
Универсальный тип.
![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/f51af495-9434-4ede-8df6-91e6480bae12)

- Store card
карточка покупок. Может отображать баланс и другую информацию.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/c9da6631-078f-4d93-ac2e-534766bd57b4)

Вы можете выбрать тип ваучера в соответствии с типом, который ваше приложение должно поддерживать.

## Во-вторых, создайте сертификат
Создайте билет в кино здесьpass Например:

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/ada00101-be5a-4ae0-b986-3549566764af)


##  Создание и заполнение пакета Pass (Создайте папку, содержащую всю информацию о Pass и файлы ресурсов)

Для создания пропусков требуется файл pass.json. Этот файл pass.json содержит всю информацию о пропуске, такую ​​как тип билета, логотип, изображение ресурса значка, время истечения срока действия, описание билета и другую информацию. Поместите pass.json и необходимые файлы ресурсов изображения в папку, а затем сгенерируйте Pass из этой папки.

Шаги создания:

- Создайте filmTicket.pass Папка, используйте.pass В качестве суффикса папки укажитеDocuments Под содержимым.
- Скачать [здесь](https://link.jianshu.com/?t=https://developer.apple.com/services-account/download?path=/iOS/Wallet_Support_Materials/WalletCompanionFiles.zip)Образец файла.
- Разархивируйте и скопируйте все содержимое папки Event.pass вfilmTicket.pass:
![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/b298a453-d044-4c0b-ae1d-02858d8fdd66)

## Установка идентификатора типа прохода и идентификатора группы (установите идентификатор типа прохода и идентификатор группы)

Каждые pass Необходимо пройти PassTypeID Ссылка на аккаунт разработчика. все PassTypeID Все проходят[Центр учетной записи разработчика](https://link.jianshu.com/?t=https://developer.apple.com/account/)управление. Хочу создатьpass , Вы должны перейти в учетную запись разработчика, чтобы настроитьPassTypeID 。

**СоздайтеPassTypeID **

На ваш [Центр учетной записи разработчика](https://link.jianshu.com/?t=https://developer.apple.com/account/),поверни[Certificates, Identifiers & Profiles](https://link.jianshu.com/?t=http://developer.apple.com/account), Выбрать Identifiers。
ВIdentifiers Далее выберитеPass Type IDs。

Щелкните в правом верхнем углу+ Кнопка.

Заполните описание иPass Type ID И выполните.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/86a29c8a-211c-4a91-9389-a9811580bef4)

ПосмотретьTeam ID:

Чтобы[Учетная запись разработчика](https://link.jianshu.com/?t=https://developer.apple.com/membercenter/)Далее выберитеMemberShip 。

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/ab9bf802-4d5a-4405-ae2a-fabb28c074b6)

**Добавить в PassTypeID с участием Team ID Чтобыpass.json **

включить filmTicket.pass Под папкойpass.json , БудетPassTypeID с участием Team ID Замените на тот, который находится под вашей учетной записью разработчика.

![image](https://github.com/mediaexplorer74/WalletPass/assets/12032735/0a69ca46-38dd-41da-b0ed-b2682a5d297b)


...



Источник: https://russianblogs.com/article/88381165179/
