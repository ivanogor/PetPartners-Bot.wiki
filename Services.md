В этом разделе представлены сервисные классы, которые отвечают за различные аспекты обработки данных и взаимодействия с пользователями через Telegram бота.

# 1.AnimalShelterPropsServiceImpl

## Описание
это сервисный класс, который отвечает за работу со свойствами приютов для животных. Он предоставляет методы для получения и добавления свойств, связанных с приютами.

## Аннотация

- **Аннотация @Service**: Указывает, что данный класс является сервисом в слое бизнес-логики приложения.
- **Аннотация @RequiredArgsConstructor**: Генерирует конструктор с аргументами для всех финальных полей класса, что позволяет использовать внедрение зависимостей.

## Зависимости

- **Logger**: Используется для логирования действий в классе.
- **AnimalShelterPropsRepository**: Репозиторий, который обеспечивает взаимодействие с базой данных для объектов типа AnimalShelterProps.

## Методы

### 1. getUserProp(Long propId, Long animalShelterId)

- **Описание**: Получает свойства приюта для животных по заданному идентификатору свойства и идентификатору приюта.
- **Параметры**:
  - Long propId: Идентификатор свойства.
  - Long animalShelterId: Идентификатор приюта.
- **Возвращаемое значение**: Возвращает объект AnimalShelterProps, соответствующий заданным параметрам.
- **Логирование**: Записывает информацию о вызове метода.

### 2. addShelterProp(AnimalShelterProps animalShelterProps)

- **Описание**: Добавляет новое свойство приюта для животных в базу данных.
- **Параметры**:
  - AnimalShelterProps animalShelterProps: Объект, который нужно добавить.
- **Возвращаемое значение**: Метод не возвращает значение (void).

### Код
```java
package pro.sky.petpartnersbot.service.impl;

import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import pro.sky.petpartnersbot.entity.AnimalShelterProps;
import pro.sky.petpartnersbot.repository.AnimalShelterPropsRepository;

/**
 * Сервис для работы со свойствами приютов для животных.
 */
@Service
@RequiredArgsConstructor
public class AnimalShelterPropsServiceImpl {
    private final Logger logger = LoggerFactory.getLogger(UserServiceImpl.class);
    private final AnimalShelterPropsRepository animalShelterPropsRepository;

    /**
     * Получает свойства приюта для животных по идентификатору свойства и идентификатору приюта.
     *
     * @param propId идентификатор свойства
     * @param animalShelterId идентификатор приюта
     * @return объект AnimalShelterProps, соответствующий заданным параметрам
     */
    public AnimalShelterProps getUserProp(Long propId, Long animalShelterId) {
        logger.info("Was invoked getVolunteerChat method");
        return animalShelterPropsRepository.getUserProp(propId, animalShelterId);
    }

    /**
     * Добавляет новое свойство приюта для животных.
     *
     * @param animalShelterProps объект AnimalShelterProps, который нужно добавить
     */
    public void addShelterProp(AnimalShelterProps animalShelterProps) {
        animalShelterPropsRepository.save(animalShelterProps);
    }
}
```

