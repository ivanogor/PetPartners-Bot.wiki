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

## 2. MessageRepository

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

## 3. PetRepository

### Описание
PetRepository — это интерфейс репозитория, предназначенный для работы с сущностью Pet. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.

- **Пользовательские запросы**: Репозиторий содержит несколько пользовательских методов для извлечения данных о питомцах на основе различных критериев.

### Поля и методы
- **Метод getAllByChatId**
  - **Описание**: Возвращает список питомцев по идентификатору чата, которые активны и не привязаны к пользователю.
  - **Параметры**:
    - Long chatId: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает список сущностей Pet.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице pets с условиями по идентификатору чата и датам действия, а также проверка на наличие связи с таблицей user_pet.

- **Метод getAllByChatIdWithUser**
  - **Описание**: Возвращает список питомцев по идентификатору чата, которые активны и привязаны к пользователю.
  - **Параметры**:
    - Long chatId: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает список сущностей Pet.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице pets с условиями по идентификатору чата и датам действия, а также проверка на наличие связи с таблицей user_pet.

- **Метод findByPetId**
  - **Описание**: Находит питомца по его идентификатору.
  - **Параметры**:
    - Long petId: Идентификатор питомца.
  - **Возвращаемое значение**: Возвращает список сущностей Pet.
  - **Запрос**: Возвращает сущность Pet.
### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pro.sky.petpartnersbot.entity.Pet;

import java.util.List;

/**
 * Репозиторий для работы с сущностями Pet.
 * Предоставляет методы для поиска и управления данными о питомцах.
 */
public interface PetRepository extends JpaRepository<Pet, Long> {

    /**
     * Возвращает список питомцев по идентификатору чата, которые активны и не привязаны к пользователю.
     *
     * @param chatId идентификатор чата
     * @return список сущностей Pet
     */
    @Query(value = "SELECT p.pet_id, " +
            "trim(COALESCE(p.name||' ','')||'('||p.pet_id||')') NAME, " +
            "age, pet_type_id, chat_id, date_from, date_to, entity_id " +
            "from pets p " +
            "where p.chat_id = ?1 " +
            "and p.date_from<=CURRENT_TIMESTAMP " +
            "and COALESCE(p.date_to,CURRENT_DATE+1)>CURRENT_TIMESTAMP " +
            "and not exists (select 1 from user_pet usp where usp.pet_id=p.pet_id)", nativeQuery = true)
    List<Pet> getAllByChatId(Long chatId);

    /**
     * Возвращает список питомцев по идентификатору чата, которые активны и привязаны к пользователю.
     *
     * @param chatId идентификатор чата
     * @return список сущностей Pet
     */
    @Query(value = "SELECT p.pet_id, " +
            "trim(COALESCE(p.name||' ','')||'('||p.pet_id||')')||' '||" +
            "(select u.user_name from users u,user_pet usp where u.chat_id = usp.chat_id and usp.pet_id = p.pet_id) NAME, " +
            "age, pet_type_id, chat_id, date_from, date_to, entity_id " +
            "from pets p " +
            "where p.chat_id = ?1 " +
            "and p.date_from<=CURRENT_TIMESTAMP " +
            "and COALESCE(p.date_to,CURRENT_DATE+1)>CURRENT_TIMESTAMP " +
            "and exists (select 1 from user_pet usp where usp.pet_id=p.pet_id)", nativeQuery = true)
    List<Pet> getAllByChatIdWithUser(Long chatId);

    /**
     * Находит питомца по его идентификатору.
     *
     * @param petId идентификатор питомца
     * @return сущность Pet
     */
    Pet findByPetId(Long petId);
}
```

## 4. PetTypeDictRepository

### Описание
PetTypeDictRepository — это интерфейс репозитория, предназначенный для работы с сущностью PetTypeDict. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.

- **Пользовательские запросы**: Репозиторий содержит несколько пользовательских методов для извлечения данных о питомцах на основе различных критериев.

### Поля и методы
- **Метод getAllActivePetTypes**
  - **Описание**: Возвращает список всех активных типов питомцев.
  - **Параметры**: Нет.
  - **Возвращаемое значение**: Возвращает список сущностей PetTypeDict.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице pet_type_dict с условиями по датам действия.

- **Метод getTypeByName**
  - **Описание**: Возвращает тип питомца по его имени.
  - **Параметры**:
    - String name: Имя питомца.
  - **Возвращаемое значение**: Возвращает сущность PetTypeDict.
  - **Запрос**: Используется аннотация @Query для выполнения SQL-запроса к таблице pet_type_dict с условиями по имени и датам действия.

- **Метод findByPetTypeId**
  - **Описание**: Находит тип питомца по его идентификатору.
  - **Параметры**:
    - Long petTypeId: Идентификатор типа питомца.
  - **Возвращаемое значение**: Возвращает сущность PetTypeDict.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import pro.sky.petpartnersbot.entity.PetTypeDict;

import java.util.List;

/**
 * Репозиторий для работы с типами питомцев.
 * Предоставляет методы для поиска и управления данными о типах питомцев.
 */
public interface PetTypeDictRepository extends JpaRepository<PetTypeDict, Long> {

    /**
     * Возвращает список всех активных типов питомцев.
     *
     * @return список сущностей PetTypeDict
     */
    @Query(value = "select * " +
            "from pet_type_dict ptd " +
            "where ptd.date_from<=CURRENT_TIMESTAMP " +
            "and COALESCE(ptd.date_to,CURRENT_DATE+1)>CURRENT_TIMESTAMP", nativeQuery = true)
    List<PetTypeDict> getAllActivePetTypes();

    /**
     * Возвращает тип питомца по его имени.
     *
     * @param name имя типа питомца
     * @return сущность PetTypeDict
     */
    @Query(value = "select * " +
            "from pet_type_dict ptd " +
            "where ptd.name = ?1 " +
            "and ptd.date_from<=CURRENT_TIMESTAMP " +
            "and COALESCE(ptd.date_to,CURRENT_DATE+1)>CURRENT_TIMESTAMP", nativeQuery = true)
    PetTypeDict getTypeByName(String name);

    /**
     * Находит тип питомца по его идентификатору.
     *
     * @param petTypeId идентификатор типа питомца
     * @return сущность PetTypeDict
     */
    PetTypeDict findByPetTypeId(Long petTypeId);
}
```

## 5. PhotoRepository

### Описание
PhotoRepository — это интерфейс репозитория, предназначенный для работы с сущностью Photo. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.

- **Пользовательские запросы**: Репозиторий содержит несколько пользовательских методов для извлечения данных о питомцах на основе различных критериев.

### Поля и методы
- **Метод findByPetId**
  - **Описание**: Находит фотографию по идентификатору питомца.
  - **Параметры**: 
    - Long petId: Идентификатор питомца.
  - **Возвращаемое значение**: Возвращает сущность Photo.

- **Метод findByChatId**
  - **Описание**: Находит фотографию по идентификатору чата.
  - **Параметры**:
    - Long chatId: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает сущность Photo.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pro.sky.petpartnersbot.entity.Photo;

/**
 * Репозиторий для работы с фотографиями.
 * Предоставляет методы для поиска и управления данными о фотографиях.
 */
public interface PhotoRepository extends JpaRepository<Photo, Long> {

    /**
     * Находит фотографию по идентификатору питомца.
     *
     * @param petId идентификатор питомца
     * @return сущность Photo
     */
    Photo findByPetId(Long petId);

    /**
     * Находит фотографию по идентификатору чата.
     *
     * @param chatId идентификатор чата
     * @return сущность Photo
     */
    Photo findByChatId(Long chatId);
}
```

## 6. PropertyDictRepository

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

## 7. UserPetRepository

### Описание
UserPetRepository — это интерфейс репозитория, предназначенный для работы с сущностью UserPet. Он наследует от JpaRepository, что позволяет использовать стандартные методы для выполнения операций CRUD (создание, чтение, обновление, удаление) и определять собственные запросы с помощью аннотаций.

### Основные функции
- **Наследование методов CRUD**: Благодаря расширению JpaRepository, репозиторий автоматически предоставляет множество методов для работы с сущностями, таких как save(), findById(), delete(), и другие.
  
- **Пользовательский запрос**: Репозиторий содержит несколько пользовательских методов для выполнения специфических запросов к базе данных.

### Поля и методы
- **Метод findByChatId**
  - **Описание**: Находит информацию о питомце пользователя по идентификатору чата.
  - **Параметры**:
    - Long chatId: Идентификатор чата.
  - **Возвращаемое значение**: Возвращает сущность UserPet.

- **Метод findByPetId**
  - **Описание**: Находит информацию о питомце пользователя по идентификатору питомца.
  - **Параметры**:
    - Long petId: Идентификатор питомца.
  - **Возвращаемое значение**:Возвращает сущность UserPet.

### Код
```java
package pro.sky.petpartnersbot.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pro.sky.petpartnersbot.entity.UserPet;

/**
 * Репозиторий для работы с сущностями UserPet.
 * Предоставляет методы для поиска и управления данными о питомцах пользователей.
 */
public interface UserPetRepository extends JpaRepository<UserPet, Long> {

    /**
     * Находит информацию о питомце пользователя по идентификатору чата.
     *
     * @param chatId идентификатор чата
     * @return сущность UserPet
     */
    UserPet findByChatId(Long chatId);

    /**
     * Находит информацию о питомце пользователя по идентификатору питомца.
     *
     * @param petId идентификатор питомца
     * @return сущность UserPet
     */
    UserPet findByPetId(Long petId);
}
```

## 8. UserPosRepository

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

## 9. UsersRepository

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