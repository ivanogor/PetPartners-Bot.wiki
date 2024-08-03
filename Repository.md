## 1. AnimalShelterPropsRepository

### Описание
AnimalShelterPropsRepository — это интерфейс репозитория, предназначенный для работы с сущностью AnimalShelterProps. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.
  
- **Пользовательский запрос**: Репозиторий содержит пользовательский метод getUserProp, который извлекает свойства приюта на основе идентификатора свойства и идентификатора чата волонтеров.

### Поля и методы
- **Метод getUserProp**
  - **Описание**: Получает идентификатор чата волонтеров для указанного свойства и приюта.
  - **Параметры**:
    - Long prop_id: Идентификатор свойства.
    - Long shelter_id: Идентификатор приюта.
  - **Возвращаемое значение**: Возвращает объект AnimalShelterProps, соответствующий заданным параметрам.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице animal_shelters_props с условиями по идентификатору свойства, идентификатору чата и датам действия.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pro.sky.petpartnersbot.entity.AnimalShelterProps;

/**
 * Репозиторий для работы с свойствами приютов для животных.
 */
public interface AnimalShelterPropsRepository extends JpaRepository<AnimalShelterProps, String> {
    /**
     * Получает идентификатор чата волонтеров для указанного свойства и приюта.
     *
     * @param prop_id идентификатор свойства
     * @param shelter_id идентификатор приюта
     * @return идентификатор чата волонтеров
     */
    @Query(value = "select * " +
                   "from animal_shelters_props asp " +
                   "where asp.prop_id = ?1 " +
                   "and asp.chat_id = ?2 " +
                   "and asp.date_from <= CURRENT_TIMESTAMP " +
                   "and COALESCE(asp.date_to, CURRENT_DATE + 1) > CURRENT_TIMESTAMP", nativeQuery = true)
    AnimalShelterProps getUserProp(Long prop_id, Long shelter_id);
}
```

## 2. AnimalShelterRepository

### Описание
AnimalShelterRepository — это интерфейс репозитория, предназначенный для работы с сущностью AnimalShelter. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) без необходимости их явного определения.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.


### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pro.sky.petpartnersbot.entity.AnimalShelter;

/**
 * Репозиторий для работы с приютами для животных.
 */
public interface AnimalShelterRepository extends JpaRepository<AnimalShelter, String> {
}
```

## 3. MessageRepository

### Описание
MessageRepository — это интерфейс репозитория, предназначенный для работы с сущностью Message. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) без необходимости их явного определения.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pro.sky.petpartnersbot.entity.Message;

/**
 * Репозиторий для работы с сообщениями.
 */
public interface MessageRepository extends JpaRepository<Message, String> {
}
```

## 4. PropertyDictRepository

### Описание
PropertyDictRepository — это интерфейс репозитория, предназначенный для работы с сущностью PropertyDict. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.
  
- **Пользовательский запрос**: Репозиторий содержит несколько пользовательских методов для выполнения специфических запросов к базе данных.

### Поля и методы
- **Метод getByEntityId**
  - **Описание**: Получает список свойств по идентификатору сущности.
  - **Параметры**:
    - Long id: Идентификатор сущности.
  - **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданным параметрам.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице property_dict с условиями по идентификатору сущности и датам действия.

- **Метод getByNameAndEntityId**
  - **Описание**: Получает свойство по имени и идентификатору сущности.
  - **Параметры**:
    - String name: Имя свойства.
    - Long id: Идентификатор сущности.
  - **Возвращаемое значение**:Возвращает объект PropertyDict, соответствующий заданным параметрам.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице property_dict с условиями по имени, идентификатору сущности и датам действия.

- **Метод getChatIdFilled**
  - **Описание**: Получает список свойств по идентификатору сущности и идентификатору чата, исключая свойства с определенным prop_id.
  - **Параметры**:
    - Long entity_id: Идентификатор сущности.
    - Long chat_id: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает список объектов PropertyDict, соответствующих заданным параметрам.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице property_dict с условиями по идентификатору сущности, идентификатору чата, исключению определенного prop_id и датам действия.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pro.sky.petpartnersbot.entity.PropertyDict;

import java.util.List;

/**
 * Репозиторий для работы со свойствами словаря.
 */
public interface PropertyDictRepository extends JpaRepository<PropertyDict, Long> {

    /**
     * Получает список свойств по идентификатору сущности.
     *
     * @param id идентификатор сущности
     * @return список объектов PropertyDict, соответствующих заданному идентификатору сущности
     */
    @Query(value = "select * " +
            "from property_dict pd " +
            "where pd.entity_id = ?1 " +
            "and pd.date_from <= CURRENT_TIMESTAMP " +
            "and COALESCE(pd.date_to, CURRENT_DATE + 1) > CURRENT_TIMESTAMP", nativeQuery = true)
    List<PropertyDict> getByEntityId(Long id);

    /**
     * Получает свойство по имени и идентификатору сущности.
     *
     * @param name имя свойства
     * @param id идентификатор сущности
     * @return объект PropertyDict, соответствующий заданным имени и идентификатору сущности
     */
    @Query(value = "select * " +
            "from property_dict pd " +
            "where pd.name = ?1 " +
            "and pd.entity_id = ?2 " +
            "and pd.date_from <= CURRENT_TIMESTAMP " +
            "and COALESCE(pd.date_to, CURRENT_DATE + 1) > CURRENT_TIMESTAMP", nativeQuery = true)
    PropertyDict getByNameAndEntityId(String name, Long id);

    /**
     * Получает список свойств по идентификатору сущности и идентификатору чата, исключая свойства с определенным prop_id.
     *
     * @param entity_id идентификатор сущности
     * @param chat_id идентификатор чата
     * @return список объектов PropertyDict, соответствующих заданным идентификаторам сущности и чата
     */
    @Query(value = "select * " +
            "from property_dict pd " +
            "where pd.entity_id = ?1 " +
            "and pd.prop_id <> 5 " +
            "and pd.date_from <= CURRENT_TIMESTAMP " +
            "and COALESCE(pd.date_to, CURRENT_DATE + 1) > CURRENT_TIMESTAMP " +
            "and exists(select 1 " +
            "from animal_shelters_props asp " +
            "where asp.chat_id = ?2 " +
            "and asp.prop_id = pd.prop_id " +
            "and asp.date_from <= CURRENT_TIMESTAMP " +
            "and COALESCE(asp.date_to, CURRENT_DATE + 1) > CURRENT_TIMESTAMP)", nativeQuery = true)
    List<PropertyDict> getChatIdFilled(Long entity_id, Long chat_id);
}
```

## 5. UserPosRepository

### Описание
UserPosRepository — это интерфейс репозитория, предназначенный для работы с сущностью UserPos. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью методов на основе имен.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.
  
- **Пользовательский запрос**: Репозиторий содержит пользовательский метод findByChatId, который извлекает пользовательскую позицию на основе идентификатора чата.

### Поля и методы
- **Метод findByChatId**
  - **Описание**: Получает пользовательскую позицию по идентификатору чата.
  - **Параметры**:
    - Long id: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает объект UserPos, соответствующий заданному идентификатору чата.
  - **Запрос**: Используется метод на основе имени для выполнения запроса к базе данных.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pro.sky.petpartnersbot.entity.UserPos;

/**
 * Репозиторий для работы с пользовательскими позициями.
 */
public interface UserPosRepository extends JpaRepository<UserPos, Long> {
    /**
     * Получает пользовательскую позицию по идентификатору чата.
     *
     * @param chatId идентификатор чата
     * @return объект UserPos, соответствующий заданному идентификатору чата
     */
    UserPos findByChatId(Long chatId);
}
```

## 6. UsersRepository

### Описание
UsersRepository — это интерфейс репозитория, предназначенный для работы с сущностью User. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью методов на основе имен и аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.
  
- **Пользовательский запрос**: Репозиторий содержит несколько пользовательских методов для выполнения специфических запросов к базе данных.

### Поля и методы
- **Метод findByChatId**
  - **Описание**: Получает пользовательскую позицию по идентификатору чата.
  - **Параметры**:
    - Long id: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает объект User, соответствующий заданному идентификатору чата.
  - **Запрос**: Используется метод на основе имени для выполнения запроса к базе данных.

- **Метод getCntByEntity**
  - **Описание**: Получает количество пользователей по идентификатору сущности.
  - **Параметры**:
    - Long entityId: Идентификатор сущности.
  - **Возвращаемое значение**: Возвращает количество пользователей, соответствующих заданному идентификатору сущности.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице users.

- **Метод findByEntityId**
  - **Описание**: Получает список пользователей по идентификатору сущности.
  - **Параметры**:
    - Long entity_id: Идентификатор сущности.
  - **Возвращаемое значение**: Возвращает список объектов User, соответствующих заданному идентификатору сущности.
  - **Запрос**: Используется метод на основе имени для выполнения запроса к базе данных.

- **Метод findByUserName**
  - **Описание**: Получает пользователя по имени пользователя.
  - **Параметры**:
    - String userName: Имя пользователя.
  - **Возвращаемое значение**: Возвращает объект User, соответствующий заданному имени пользователя.
  - **Запрос**: Используется метод на основе имени для выполнения запроса к базе данных.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pro.sky.petpartnersbot.entity.User;

import java.util.List;

/**
 * Репозиторий для работы с пользователями.
 */
public interface UsersRepository extends JpaRepository<User, Long> {
    /**
     * Получает пользователя по идентификатору чата.
     *
     * @param chatId идентификатор чата
     * @return объект User, соответствующий заданному идентификатору чата
     */
    User findByChatId(Long chatId);

    /**
     * Получает количество пользователей по идентификатору сущности.
     *
     * @param entityId идентификатор сущности
     * @return количество пользователей, соответствующих заданному идентификатору сущности
     */
    @Query(value = "select count(1) from users where entity_id = ?1", nativeQuery = true)
    int getCntByEntity(Long entityId);

    /**
     * Получает список пользователей по идентификатору сущности.
     *
     * @param entity_id идентификатор сущности
     * @return список объектов User, соответствующих заданному идентификатору сущности
     */
    List<User> findByEntityId(Long entity_id);

    /**
     * Получает пользователя по имени пользователя.
     *
     * @param userName имя пользователя
     * @return объект User, соответствующий заданному имени пользователя
     */
    User findByUserName(String userName);
}
```