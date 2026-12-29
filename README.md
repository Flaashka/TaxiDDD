# TaxiDDD

TaxiDDD — учебный проект на C# и .NET 10 по предметно-ориентированному проектированию (Domain-Driven Design, DDD). На примере заказа такси он показывает, как хранить состояние и правила его изменения в доменной модели.

Заказ можно создать без адреса назначения и указать его позже. После назначения водителя заказ ожидает подачи машины, затем поездку можно начать и завершить. Отменить заказ можно до начала поездки.

## Сборка и тесты

Понадобится [.NET SDK 10](https://dotnet.microsoft.com/download/dotnet/10.0). Выполните в терминале:

```sh
git clone https://github.com/Flaashka/TaxiDDD.git
cd TaxiDDD
dotnet test Ddd.Taxi.sln
```

Команда восстановит пакеты NuGet, соберёт решение и запустит тесты NUnit. Для отдельной сборки используйте `dotnet build Ddd.Taxi.sln`.

## С чего начать читать код

| Файл | Что в нём |
| --- | --- |
| [TaxiOrder.cs](Domain/TaxiOrder.cs) | Данные заказа и правила перехода между статусами. |
| [TaxiApi.cs](Domain/TaxiApi.cs) | Операции над заказом и форматирование сводки. |
| [DriversRepository.cs](Domain/DriversRepository.cs) | Учебная заглушка, которая возвращает водителя с идентификатором `15`. |
| [Entity.cs](Infrastructure/Entity.cs) и [ValueType.cs](Infrastructure/ValueType.cs) | Базовые классы для сущностей с идентификатором и объектов, сравниваемых по значениям свойств. |
| [TaxiOrder_Should.cs](Ddd.Taxi.Tests/TaxiOrder_Should.cs) и [ValueType_Tests.cs](Ddd.Taxi.Tests/ValueType_Tests.cs) | Примеры сценариев заказа и проверки равенства объектов-значений. |

Заказ и водитель наследуются от `Entity<int>`. Адрес, имя человека и данные автомобиля реализованы как объекты-значения.

Тесты находятся в отдельном проекте [Ddd.Taxi.Tests](Ddd.Taxi.Tests/Ddd.Taxi.Tests.csproj) — основной проект `Ddd.Taxi.csproj` содержит только производный код.
