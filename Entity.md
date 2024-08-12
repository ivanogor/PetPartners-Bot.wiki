В этом разделе описываются сущности, используемые в проекте PetPartnersBot\. Каждая сущность представляет собой таблицу в базе данных и содержит соответствующие поля и аннотации для работы с JPA \(Java Persistence API\)\.

## 1. AnimalShelterProps

### Описание
Сущность `AnimalShelterProps` представляет свойства приютов для животных\. Этот класс отображается на таблицу `animal_shelters_props` в базе данных\.

### Поля
- **animalSheltersPropsId**
  - Уникальный идентификатор свойства приюта. Является первичным ключом и генерируется автоматически\.

- **propId**
  - Идентификатор свойства.

- **propVal**
  - Значение свойства.

- **chatId**
  - Идентификатор чата, связанного с питомником\.

- **dateFrom**
  - Дата начала действия свойства. По умолчанию устанавливается на текущее время\.

- **dateTo**
  - Дата окончания действия свойства.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая свойства приютов для животных. Этот класс отображается на таблицу "animal_shelters_props" в базе данных.
 */
@Entity
@Data
@Table(name = "animal_shelters_props")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class AnimalShelterProps {
    @Id
    @SequenceGenerator(name = "animal_shelters_props_seq", sequenceName = "animal_shelters_props_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "animal_shelters_props_seq")
    @Column(name = "animal_shelters_props_id")
    private Long animalSheltersPropsId;

    @Column(name = "prop_id")
    private Long propId;

    @Column(name = "prop_val")
    private String propVal;

    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "date_from")
    @Builder.Default
    private LocalDateTime dateFrom = LocalDateTime.now();

    @Column(name = "date_to")
    private LocalDateTime dateTo;
}
```

## 2. Message

### Описание
Сущность `Message` представляет сообщение в базе данных. Этот класс отображает таблицу `messages` в базе данных и содержит информацию о тексте и типе сообщения.

### Поля
- **type**
  - Тип сообщения. Является первичным ключом.

- **text**
  - Текст сообщения.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Сущность, представляющая сообщение в базе данных.
 * Этот класс отображает таблицу "messages" в базе
данных и содержит информацию о тексте и типе сообщения.
 */
@Data
@Entity
@Table(name = "messages")
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Message {
    @Id
    @Column(name = "type")
    private String type;

    @Column(name = "text")
    private String text;
}
```

## 3. Pet

### Описание
Сущность Pet представляет животное, находящееся в приюте. Этот класс отображается на таблицу pets в базе данных.

### Поля
- **petId**
  - Уникальный идентификатор животного. Является первичным ключом и генерируется автоматически.

- **name**
  - Имя животного.

- **age**
  - Возраст животного.

- **petTypeId**
  - Идентификатор типа животного.

- **chatId**
  - Идентификатор чата, связанного с животным.

- **dateFrom**
  - Дата и время начала пребывания животного в приюте. По умолчанию устанавливается текущая дата и время.

- **dateTo**
  - Дата и время окончания пребывания животного в приюте.

- **text**
  - Дата и время начала пребывания животного в приюте. По умолчанию устанавливается текущая дата и время.

- **entityId**
  - Идентификатор сущности, связанной с животным.
### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Entity
@Data
@Table(name = "pets")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class Pet {
    @Id
    @SequenceGenerator(name = "pets_seq", sequenceName = "pets_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "pets_seq")
    @Column(name = "pet_id")
    private Long petId;

    @Column(name = "name")
    private String name;

    @Column(name = "age")
    private String age;

    @Column(name = "pet_type_id")
    private Long petTypeId;

    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "date_from")
    @Builder.Default
    private LocalDateTime dateFrom = LocalDateTime.now();

    @Column(name = "date_to")
    private LocalDateTime dateTo;

    @Column(name = "entity_id")
    private Long entityId;
}
```

## 4. PropertyDict

### Описание
Сущность PropertyDict представляет словарь свойств в базе данных. Этот класс отображает таблицу property_dict в базе данных и содержит информацию о различных свойствах, включая идентификатор свойства, имя, даты начала и окончания, а также идентификатор сущности.

### Поля
- **propId**
  - Идентификатор свойства. Является первичным ключом.

- **name**
  - Название свойства.

- **dateFrom**
  - Дата начала действия свойства.

- **dateTo**
  - Дата окончания действия свойства.

- **entityId**
  - Идентификатор сущности, к которой относится свойство.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая словарь свойств.
 * Эта сущность используется для хранения информации о различных свойствах в базе данных.
 */
@Entity
@Data
@Table(name = "property_dict")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class PropertyDict {

    @Id
    @Column(name = "prop_id")
    private Long propId;

    @Column(name = "name")
    private String name;

    @Column(name = "date_from")
    private LocalDateTime dateFrom;

    @Column(name = "date_to")
    private LocalDateTime dateTo;

    @Column(name = "entity_id")
    private Long entityId;
}
```

## 4. User

### Описание
Сущность User представляет пользователя в базе данных. Этот класс отображает таблицу users в базе данных и содержит информацию о пользователе, включая его идентификатор чата, имя пользователя, контактные данные, дату усыновления питомца и другие атрибуты.

### Поля
- **chatId**
  - Идентификатор чата пользователя. Является первичным ключом.

- **name**
  - Имя пользователя.

- **contacts**
  - Контактные данные пользователя.

- **adoptionDate**
  - Дата усыновления питомца.

- **entityId**
  - Идентификатор сущности, к которой относится свойство.

- **shlId**
  - Идентификатор приюта.

### Код
```java
package pro.sky.petpartnersbot.entity;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import jakarta.persistence.*;

import java.time.LocalDateTime;

/**
 * Сущность, представляющая пользователя в базе данных.
 * Этот класс отображает таблицу "users" в базе данных и содержит информацию о пользователе,
 * включая его идентификатор чата, имя пользователя, контактные данные, дату усыновления питомца и другие атрибуты.
 */
@Entity
@Data
@Table(name = "users")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class User {
    @Id
    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "user_name")
    private String userName;

    @Column(name = "contacts")
    private String contacts;

    @Column(name = "adoption_date")
    private LocalDateTime adoptionDate;

    @Column(name = "entity_id")
    private Long entityId;

    @Column(name = "shl_id")
    private Long shlId;
}
```

## 5. UserPos

### Описание
Сущность UserPos представляет текущую и предыдущую позиции пользователя в базе данных. Этот класс отображает таблицу user_pos в базе данных и содержит информацию о текущей и предыдущей позициях пользователя, а также его идентификатор чата.

### Поля
- **chatId**
  - Идентификатор чата пользователя. Является первичным ключом.

- **pos**
  - Текущая позиция пользователя.

- **prevPos**
  - Предыдущая позиция пользователя.

### Код
```java
package pro.sky.petpartnersbot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Data
@Table(name = "user_pos")
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class UserPos {
    @Id
    @Column(name = "chat_id")
    private Long chatId;

    @Column(name = "pos")
    private String pos;

    @Column(name = "prev_pos")
    private String prevPos;
}
```