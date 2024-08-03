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